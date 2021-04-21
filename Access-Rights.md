_References: [Security](https://www.odoo.com/documentation/13.0/reference/security.html), [group attr](https://www.odoo.com/documentation/13.0/reference/views.html)_

Security is a lot about access rights and managing users in groups. Usually, you grant some privileges to groups which holds users. Depending on those groups, you may or may not have access to CRUD operations.

## Creation

Define the initial on [csv file](https://github.com/nni-odoo/howtos/blob/main/openacademy/security/ir.model.access.csv). Always initialize managers that have permission to all (so that you can find your application on the web). The group management records and data should be hold on the xml file usually named [security.xml](https://github.com/nni-odoo/howtos/blob/main/openacademy/security/security.xml).

If you want it to be visible, use res.groups so that you can manage res.users and res.groups on user settings. 

Follow the format as specified for the csv. If you want to create new groups, should create it on csv file under group_id/id column which you will refer on the xml data file for groups under [implied_ids](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/openacademy/security/security.xml#L23).

## Managing Access

You can put the group access on [view](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/openacademy/views/session_views.xml#L29-L35), [field](https://github.com/odoo/odoo/blob/8033467be6062e46e81d9250a0be2162d5c13cc9/addons/base_gengo/models/res_company.py#L10), [data](https://github.com/odoo/odoo/blob/10.0/addons/sales_team/security/sales_team_security.xml#L36).

Or, you can also restrict further accesses by using [record rule](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/openacademy/security/security.xml#L27-L51) declared on security.xml without it being attached to the views. 