## Create Widget

To create widget, [extend](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/static/src/js/warning_widget.js#L6-L37) it from Widget as usual and [add it to widget registry](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/static/src/js/warning_widget.js#L39).

Once added to registry, you can add it to [xml view](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/views/awesome_tshirt_views.xml#L14). Then you can refer to the [record](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/static/src/js/warning_widget.js#L13) information. You can access it through [record.data](https://github.com/nni-odoo/howtos/blob/a43bc7255d51c7aa9bcdd57e14a80194b98bd56e/awesome_tshirt/static/src/js/warning_widget.js#L24).

