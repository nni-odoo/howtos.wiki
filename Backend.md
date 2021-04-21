# Backend

[link](https://www.odoo.com/slides/slide/models-fields-and-relations-767?fullscreen=1)

There are 2 use cases, Openacademy (course management) and Library (library management).


## Initialize

To initialize the structure for new module:
```shell
/path/to/odoo-bin scaffold <module name> <path/to/output/location>
```

By the end of the project, the structure should look like this:

```
<module name>
|___ controllers/  # routing-related functionalities
|___ demo/  # or data/, to store the data or demo xml file
|___ models/  # modelling for files
|___ report/  # any qweb report related files
|___ security/  # csv (and xml) files to manage access rights and privileges.
|___ static/  # static files(js scripts, icons, scss), usually related to front-end stuff
|___ views/  # main views that are related to models
|___ wizard/  # wizard related functionalities, can be put under models as well.
|___ __init__.py  # put any python-containing directories on here
|___ __manifest__.py  # manifest for modules, important information of structure here
```

