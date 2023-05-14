# Welcome to the group-d-sys-admin-tasks wiki!

Team Members:

- Gregory Seal
- Francis Hayden

 ## Useful Commands / Locations

 Clear cache ` sudo sync && sudo echo 3 | sudo tee /proc/sys/vm/drop_caches `
 
 Refresh puppet on agent nodes ` sudo /opt/puppetlabs/bin/puppet agent --test `
 
 Site.pp (to manage modules run on each node) ` /etc/puppetlabs/code/environments/production/manifests/site.pp `
 
 Modules folder (add modules here) `/etc/puppetlabs/code/modules `

## Module Structure

```
 module_name
   ├── files
   ├── templates
   │      └── module_name.conf.erb
   └── manifests
          └── init.pp
```
