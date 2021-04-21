_References: [Widgets](https://www.odoo.com/documentation/12.0/reference/javascript_reference.html#widgets), [QWeb template engine](https://www.odoo.com/documentation/12.0/reference/qweb.html)._

## Creating Widget

Defining widget can be done in each its own file by [extending a widget](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/static/src/js/my_counter.js#L1-L14). Also, you need to define the [view](https://github.com/nni-odoo/howtos/blob/main/awesome_tshirt/static/src/xml/counter.xml).

If you want to add events (onclick, onchange, etc.), register in [events](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/static/src/js/my_counter.js#L16-L18). Then you can [import the widget](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/static/src/js/awesome_dashboard.js#L16) from somewhere else. Then, the widget can also be [appended or inserted](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/static/src/js/awesome_dashboard.js#L82) somewhere else.

If there is any appending or inserting needed, use [qweb.render](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/static/src/js/awesome_dashboard.js#L65).



