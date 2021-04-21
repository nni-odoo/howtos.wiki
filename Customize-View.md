_References: [customize](https://www.odoo.com/documentation/12.0/reference/javascript_cheatsheet.html#customizing-an-existing-view), [renderButtons](https://github.com/odoo/odoo/blob/57decbbed6d3d8899b09a58361ae9b30d39a9c03/addons/web/static/src/js/chrome/abstract_action.js#L73), [updateButtons](https://github.com/odoo/odoo/blob/57decbbed6d3d8899b09a58361ae9b30d39a9c03/addons/web/static/src/js/views/form/form_controller.js#L391), 

When customizing a particular view, you should modify/extend the [controller](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/static/src/js/order_form_view.js#L17), [view](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/static/src/js/order_form_view.js#L80), and optionally renderer.

By default, the form view itself already contains some buttons referred to [this.$buttons](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/static/src/js/order_form_view.js#L34).

And if you want to edit behaviour of buttons upon interacting is in [_updateButtons](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/static/src/js/order_form_view.js#L38).

If you have changed the controller, you need to modify it in the view by adding it into [configuration](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/static/src/js/order_form_view.js#L80-L84).

By the end, [add it to view_registry as well](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/static/src/js/order_form_view.js#L86).

