# cluster_hpc

Rol de Ansible que despliega un clúster HPC sobre Ubuntu Server partiendo de máquinas limpias:

| Parte | Servidor (`servidor`) | Nodos (`nodos`) |
|-------|-----------------------|-----------------|
| LDAP | `slapd` con unidades, grupos y usuarios de prueba; también es cliente | Clientes `nslcd` (NSS y PAM) |
| NFS / autofs | Exporta `/home` y `/export` a la red interna | `autofs` monta `/home/<usuario>` y `/export/apps` |
| Slurm | `munge` + `slurmctld` | `munge` + `slurmd`, integrados en las colas |
| Environment Modules | `environment-modules`, aplicación de prueba en `/export/apps` y modulefile `test` | `environment-modules` y modulefile `test` |

## Instalación

```bash
ansible-galaxy role install sebaslayy.cluster_hpc
```

## Inventario

Dos grupos: `servidor` (una máquina) y `nodos`.

```ini
[servidor]
compute-0-0 ansible_connection=local

[nodos]
compute-0-[1:3]

[cluster:children]
servidor
nodos

[all:vars]
ansible_user=root
```

## Playbook

```yaml
- hosts: cluster
  become: true
  roles:
    - role: sebaslayy.cluster_hpc
      vars:
        ldap_admin_password: "{{ vault_ldap_admin_password }}"
```

```bash
ansible-playbook -i inventario.ini site.yml
```

Cada parte se puede lanzar sola con `--tags ldap`, `--tags nfs`, `--tags slurm` o `--tags modules`.

## Variables principales

Ver `defaults/main.yml`.

| Variable | Por defecto | Para qué |
|----------|-------------|----------|
| `ldap_dominio` | `ldap.sebasoutes.local` | Dominio; de él sale `ldap_base` (`dc=ldap,dc=sebasoutes,dc=local`) |
| `ldap_admin_password` | `admin` | Contraseña de `cn=admin` (cámbiala) |
| `ldap_usuarios` / `ldap_grupos` | 6 usuarios en los grupos A, B y C | Árbol que se carga en el LDAP |
| `nfs_exports` | `/home`, `/export` | Directorios exportados a `cluster_red` |
| `slurm_particiones` | `outes` (compute-0-1) y `louis` (compute-0-[2-3], por defecto) | Colas de Slurm |
| `slurm_cpus` / `slurm_memoria_mb` | `1` / `900` | Recursos de cada nodo |

## Comprobación

```bash
getent passwd sebasoutes_01
ssh compute-0-1 'ls /home/sebasoutes_01'
sinfo
su - sebasoutes_01 -c 'module avail; sbatch script.sh'
```

## Licencia

MIT

## Autor

Sebas Outes, ASIR2.
