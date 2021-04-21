_References: [Field Widget](https://www.odoo.com/documentation/12.0/reference/javascript_cheatsheet.html#creating-a-new-field-widget), [AbstractField](https://www.odoo.com/documentation/12.0/reference/javascript_reference.html#abstractfield), [Field Registry](https://github.com/odoo/odoo/blob/57decbbed6d3d8899b09a58361ae9b30d39a9c03/addons/web/static/src/js/fields/field_registry.js)._

Preparing an extended view. Take an existing view and [extend it](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/static/src/js/img_preview.js#L7-L29). The function specified for [readonly](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/static/src/js/img_preview.js#L18) to define the values. It will create a certain image and [add it to field registry](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/static/src/js/img_preview.js#L33). 

## Edit existing

If there is an existing field widget, we can [modify](https://www.odoo.com/documentation/12.0/reference/javascript_cheatsheet.html#modifying-an-existing-field-widget) it in place.

Once added to field registry, you can refer it to fields inside the [field element](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/views/awesome_tshirt_views.xml#L21).