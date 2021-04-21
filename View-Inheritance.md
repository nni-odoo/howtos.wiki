_References: [View Inheritance](https://www.odoo.com/documentation/13.0/reference/views.html#inheritance)_

View inheritance can be used to extend existing views and need to use [inherit_id attribute](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/library/views/book_views.xml#L64). Afterwards, simply assume like you are editing the views by referring to that particular existing view like [this](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/library/views/book_views.xml#L60-L104).

If you want to change the view defined by action from existing model, define each with the ir.actions.act_window_view.
For example if [book inherits product.product](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/library/models/book.py#L5-L8), by default it will display views originating from product.product.form or product.product.tree. To override this, actions should add extra layer.

[Action](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/library/views/book_views.xml#L131-L136) -> [Action View with view_id='reference_id'](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/library/views/book_views.xml#L138-L150) -> [Views](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/library/views/book_views.xml#L6-L58).

