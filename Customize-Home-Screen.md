_References: [session](https://www.odoo.com/documentation/12.0/reference/javascript_reference.html#adding-information-to-the-session)_.


You can modify some view through monkey patching by ["including"](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/static/src/js/home_menu.js#L10) it and add a [_render](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/static/src/js/home_menu.js#L12) method. 

Sometimes you want to add some information to server first in the [ir_http](https://github.com/nni-odoo/howtos/blob/main/awesome_tshirt/models/ir_http.py) and add [session_info](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/models/ir_http.py#L8) function. and put it on [res['..']](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/models/ir_http.py#L10).

Then on the js file take the variable from [session](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/models/ir_http.py#L10) variable.