_References: [defining module](https://www.odoo.com/documentation/12.0/reference/javascript_reference.html#javascript-module-system), [client action](https://www.odoo.com/documentation/12.0/reference/javascript_reference.html#adding-a-client-action).


## Setup

All the assets, related to xml and scss files should be included in the [assets.xml file](https://github.com/nni-odoo/howtos/blob/main/awesome_tshirt/static/src/xml/assets.xml) and inlcude it in [__manifest__](https://github.com/nni-odoo/howtos/blob/main/awesome_tshirt/__manifest__.py) under [data](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/__manifest__.py#L19).

## Creating Widget/Client Action

Every widgets in js should be put on static/src/js/ and include in assets.xml. Define the [widget](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/static/src/js/awesome_dashboard.js#L3). declare [imports](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/static/src/js/awesome_dashboard.js#L10-L15) before anything. 

Client action is an extension of widget such that you can register the client action to open it as a view. Client action is created through [AbstractAction](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/static/src/js/awesome_dashboard.js#L20) and defining [template](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/static/src/js/awesome_dashboard.js#L24) which should be an existing template in [xml](https://github.com/nni-odoo/howtos/blob/main/awesome_tshirt/static/src/xml/awesome_dashboard.xml), with appropriate [t-name](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/static/src/xml/awesome_dashboard.xml#L4). 

Don't forget to add it to [action registry](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/static/src/js/awesome_dashboard.js#L149). You can refer to it inside [menuitem](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/views/awesome_tshirt_views.xml#L116) with action. 



