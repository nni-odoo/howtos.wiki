_References: [do_action](https://github.com/odoo/odoo/blob/9393a0eba88cad6184b5255a11f6a5a2996528cc/addons/web/static/src/js/core/service_mixins.js#L187), [another do_action](https://github.com/odoo/odoo/blob/9393a0eba88cad6184b5255a11f6a5a2996528cc/addons/web/static/src/js/tools/debug_manager.js#L285), [res_partner action](https://github.com/odoo/odoo/blob/a0ff2966b6db4e652fdc19a2f792af8cf3e5ce69/odoo/addons/base/views/res_partner_views.xml#L585)._


## Adding some actions to buttons

[Display of buttons](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/static/src/xml/awesome_dashboard.xml#L16-L20) are prepared first and then [register the events](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/static/src/js/awesome_dashboard.js#L28-L30). 

For each button you can register action by the do_action. You can do_action from a [defined action](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/static/src/js/awesome_dashboard.js#L105).

You can also define it [on the spot](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/static/src/js/awesome_dashboard.js#L108-L117). Can also involve some [events](https://github.com/nni-odoo/howtos/blob/main/awesome_tshirt/static/src/js/awesome_dashboard.js#L123-L133). 

## External Library 
You can also take from another module which is [external library](https://github.com/nni-odoo/howtos/blob/main/awesome_tshirt/static/src/js/chart_widget.js) by referring it in [jsLibs](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/static/src/js/chart_widget.js#L13).

## Lifecycle
The lifecycle of widget is helpful in knowing when we load some data before rendering the view. [Usual lifecycle used](https://github.com/nni-odoo/howtos/blob/main/awesome_tshirt/static/src/js/awesome_dashboard.js#L37-L62).

## Delegating action to python

Sometimes you can call on particular function that you can send by [_rpc](https://www.odoo.com/documentation/12.0/reference/javascript_reference.html#rpcs). Where you can use controller's [routing](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/static/src/js/awesome_dashboard.js#L53-L58)(connected to this [controller](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/controllers/main.py#L44)) or simply a particular [model's method](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/static/src/js/order_form_view.js#L61-L70). [Referred method](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/models/order.py#L55-L66).
