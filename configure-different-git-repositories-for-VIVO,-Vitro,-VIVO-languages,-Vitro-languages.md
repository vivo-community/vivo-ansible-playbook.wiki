### Configure git repositories for VIVO, Vitro, VIVO-languages, Vitro-languages
The configuration of the git repositories used to clone VIVO, Vitro, VIVO-languages, Vitro-languages can be found in the [ansible-role-vivo](https://github.com/vivo-community/ansible-role-vivo) variables file `vars/main.yml`. 
There the git repositories are set as well as the git branches based on the specified `vivo_version`:

```yaml
# vivo & vitro & their language packages on github
vivo_vitro_giturl: https://github.com/vivo-project/Vitro.git
vivo_vivo_giturl: https://github.com/vivo-project/VIVO.git
vivo_vitrolang_giturl: https://github.com/vivo-project/Vitro-languages.git
vivo_vivolang_giturl: https://github.com/vivo-project/VIVO-languages.git

# map version to gitbranch name
_vivo_version2branch:
  1.12.1: rel-1.12.1-maint
  1.12.2: rel-1.12.2-maint
vivo_vitro_gitbranch: "{{ _vivo_version2branch[vivo_version] }}"
vivo_vivo_gitbranch: "{{ _vivo_version2branch[vivo_version] }}"
vivo_vitrolang_gitbranch: "{{ _vivo_version2branch[vivo_version] }}"
vivo_vivolang_gitbranch: "{{ _vivo_version2branch[vivo_version] }}"
```

If you would like to diverge from one or multiple of these git repositories and/or branches, simply overwrite their values in the playbook,
e.g. switch out the Vitro repo and branch with your own development like:

```yaml
    - role: vivo_community.vivo
      vivo_vitro_giturl: https://my-own-git-repo.com/vivo-project/Vitro.git
      vivo_vitro_gitbranch: my-development-branch
```