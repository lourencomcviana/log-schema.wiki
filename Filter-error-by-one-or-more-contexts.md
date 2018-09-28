Filter error by one or more contexts
``` sql
select * from log_audit.v_log_recent
wHERE ID_CONTEXT IN (
  SELECT cr.id_context
  FROM LOG_AUDIT.t_context cr
  START WITH cr.CONTEXT = 'ERRO'
  CONNECT BY cr.id_context_father = PRIOR cr.id_context
)
AND
ID_CONTEXT IN (
  SELECT cr.id_context
  FROM LOG_AUDIT.t_context cr
  START WITH cr.CONTEXT = 'PROCESS'
  CONNECT BY cr.id_context_father = PRIOR cr.id_context
);
```