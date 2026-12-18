-- =====================================================================
-- Registro de horas de empleados - Esquema para Supabase (PostgreSQL)
-- Pegar completo en: Supabase > SQL Editor > New query > Run
-- Horario base: comida fija de 1 hora. Zona horaria: America/Mexico_City
-- =====================================================================

-- ---------------------------------------------------------------------
-- 1. TABLAS
-- ---------------------------------------------------------------------

-- Empleados (cada empleado se vincula a un usuario de Supabase Auth)
create table public.empleados (
  id              uuid primary key default gen_random_uuid(),
  auth_user_id    uuid unique references auth.users(id) on delete set null,
  numero_empleado text unique not null,
  nombre          text not null,
  apellidos       text not null,
  puesto          text,
  correo          text unique,
  fecha_ingreso   date,
  activo          boolean not null default true,
  creado_en       timestamptz not null default now()
);

-- Administradores / supervisores (quienes ven y corrigen todo)
create table public.administradores (
  user_id   uuid primary key references auth.users(id) on delete cascade,
  rol       text not null default 'ADMIN' check (rol in ('ADMIN', 'SUPERVISOR')),
  creado_en timestamptz not null default now()
);

-- Registros de asistencia: un evento por fila
create table public.registros (
  id          bigint generated always as identity primary key,
  empleado_id uuid not null references public.empleados(id),
  tipo        text not null
              check (tipo in ('ENTRADA', 'INICIO_COMIDA', 'FIN_COMIDA', 'SALIDA')),
  fecha_hora  timestamptz not null default now(),
  notas       text,
  editado_por uuid references auth.users(id),  -- se llena si un admin captura/corrige
  creado_en   timestamptz not null default now()
);

create index idx_registros_empleado_fecha
  on public.registros (empleado_id, fecha_hora);

-- ---------------------------------------------------------------------
-- 2. FUNCIONES AUXILIARES
-- ---------------------------------------------------------------------

-- ¿El usuario que hace la consulta es administrador?
create or replace function public.es_admin()
returns boolean
language sql stable security definer set search_path = public as $$
  select exists (
    select 1 from public.administradores where user_id = auth.uid()
  );
$$;

-- id de empleado del usuario actual (solo si está activo)
create or replace function public.mi_empleado_id()
returns uuid
language sql stable security definer set search_path = public as $$
  select id from public.empleados
  where auth_user_id = auth.uid() and activo;
$$;

-- ---------------------------------------------------------------------
-- 3. VALIDACIÓN DE CHECADAS (trigger)
--    - Empleados: la hora la pone el servidor (no se puede falsear)
--    - Empleados: la secuencia del día debe ser
--      ENTRADA -> INICIO_COMIDA -> FIN_COMIDA -> SALIDA
--    - Administradores: pueden capturar/corregir; queda su id en editado_por
-- ---------------------------------------------------------------------
create or replace function public.validar_registro()
returns trigger
language plpgsql security definer set search_path = public as $$
declare
  ultimo text;
begin
  if public.es_admin() then
    new.editado_por := auth.uid();
    return new;
  end if;

  new.fecha_hora  := now();
  new.editado_por := null;

  select tipo into ultimo
  from public.registros
  where empleado_id = new.empleado_id
    and (fecha_hora at time zone 'America/Mexico_City')::date
        = (new.fecha_hora at time zone 'America/Mexico_City')::date
  order by fecha_hora desc, id desc
  limit 1;

  if ultimo is null and new.tipo <> 'ENTRADA' then
    raise exception 'El primer registro del día debe ser ENTRADA';
  elsif ultimo = 'ENTRADA' and new.tipo not in ('INICIO_COMIDA', 'SALIDA') then
    raise exception 'Después de la ENTRADA sigue INICIO_COMIDA o SALIDA';
  elsif ultimo = 'INICIO_COMIDA' and new.tipo <> 'FIN_COMIDA' then
    raise exception 'Después de iniciar comida debes registrar FIN_COMIDA';
  elsif ultimo = 'FIN_COMIDA' and new.tipo <> 'SALIDA' then
    raise exception 'Después de terminar la comida sigue la SALIDA';
  elsif ultimo = 'SALIDA' then
    raise exception 'Ya registraste tu salida el día de hoy';
  end if;

  return new;
end;
$$;

create trigger trg_validar_registro
  before insert on public.registros
  for each row execute function public.validar_registro();

-- ---------------------------------------------------------------------
-- 4. SEGURIDAD (Row Level Security)
--    Imprescindible: la llave "anon" de Supabase queda visible en el sitio,
--    así que estas reglas son las que protegen los datos.
-- ---------------------------------------------------------------------
alter table public.empleados       enable row level security;
alter table public.administradores enable row level security;
alter table public.registros       enable row level security;

-- Empleados: cada quien ve su ficha; el admin ve y edita todo
create policy empleados_ver_propio on public.empleados
  for select using (auth_user_id = auth.uid());

create policy empleados_admin on public.empleados
  for all using (public.es_admin()) with check (public.es_admin());

-- Administradores: solo puedes ver tu propio registro de admin
-- (para dar de alta admins usa el SQL Editor)
create policy administradores_ver_propio on public.administradores
  for select using (user_id = auth.uid());

-- Registros: el empleado ve e inserta solo los suyos; el admin ve todo,
-- captura y corrige. Nadie puede borrar (queda auditoría).
create policy registros_ver on public.registros
  for select using (empleado_id = public.mi_empleado_id() or public.es_admin());

create policy registros_insertar_propio on public.registros
  for insert with check (empleado_id = public.mi_empleado_id());

create policy registros_admin_insertar on public.registros
  for insert with check (public.es_admin());

create policy registros_admin_actualizar on public.registros
  for update using (public.es_admin()) with check (public.es_admin());

-- ---------------------------------------------------------------------
-- 5. VISTAS PARA REPORTES
-- ---------------------------------------------------------------------

-- Una fila por empleado y día, con sus 4 checadas
create or replace view public.horas_diarias
with (security_invoker = true) as
select
  r.empleado_id,
  e.numero_empleado,
  e.nombre || ' ' || e.apellidos as empleado,
  (r.fecha_hora at time zone 'America/Mexico_City')::date as fecha,
  min(r.fecha_hora) filter (where r.tipo = 'ENTRADA')       as entrada,
  min(r.fecha_hora) filter (where r.tipo = 'INICIO_COMIDA') as inicio_comida,
  max(r.fecha_hora) filter (where r.tipo = 'FIN_COMIDA')    as fin_comida,
  max(r.fecha_hora) filter (where r.tipo = 'SALIDA')        as salida
from public.registros r
join public.empleados e on e.id = r.empleado_id
group by
  r.empleado_id, e.numero_empleado, e.nombre, e.apellidos,
  (r.fecha_hora at time zone 'America/Mexico_City')::date;

-- Horas trabajadas: salida - entrada - comida.
-- Si no hay checada de comida, se descuenta la hora fija de 1 hora.
create or replace view public.reporte_horas
with (security_invoker = true) as
select
  d.*,
  fin_comida - inicio_comida as duracion_comida,
  (fin_comida - inicio_comida) > interval '1 hour' as excedio_comida,
  case
    when entrada is not null and salida is not null then
      salida - entrada - coalesce(fin_comida - inicio_comida, interval '1 hour')
  end as horas_trabajadas
from public.horas_diarias d;

grant select on public.horas_diarias, public.reporte_horas to authenticated;

-- ---------------------------------------------------------------------
-- 6. DESPUÉS DE EJECUTAR ESTO (ejemplos, descomenta y ajusta)
-- ---------------------------------------------------------------------
-- a) Crea los usuarios en Supabase > Authentication > Users (correo + contraseña).
-- b) Copia el UUID de cada usuario y dalo de alta:
--
-- insert into public.empleados (auth_user_id, numero_empleado, nombre, apellidos, puesto)
-- values ('UUID-DEL-USUARIO', '001', 'Ana', 'Pérez López', 'Vendedora');
--
-- insert into public.administradores (user_id, rol)
-- values ('UUID-DEL-USUARIO-ADMIN', 'ADMIN');
