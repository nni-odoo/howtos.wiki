_References: [Wizard](https://www.odoo.com/documentation/13.0/howtos/backend.html#wizards)_


Wizards often are declared inside a particular [wizard/ directory](https://github.com/nni-odoo/howtos/tree/main/library/wizard) for readability.

Wizards are registered inside an action for a particular form view. The [model](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/library/wizard/select_books.py#L3-L16) usually contains [fields](https://github.com/nni-odoo/howtos/blob/main/library/wizard/select_books.py#L13-L15) that refer to other tables. Usually, put [default_get](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/library/wizard/select_books.py#L7-L11) and [create](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/library/wizard/select_books.py#L18-L21) methods (_just follow the format_). 

Just like normal action->view format, create the [views](https://github.com/nni-odoo/howtos/blob/main/library/wizard/select_book_views.xml) as well. Intialized with [act_window](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/library/wizard/select_book_views.xml#L23-L29). The res_model has to follow the wizard while binding_model should be corresponding to where we want to attach this action to. 
Next is to see the [view](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/library/wizard/select_book_views.xml#L4-L21). 

Usually in wizards, it contains [smart buttons](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/library/wizard/select_book_views.xml#L14-L17), which when clicked, will run some functions. The [name](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/library/wizard/select_book_views.xml#L14) attribute is the one that calls that particular method name which should be defined on the model's [code](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/library/wizard/select_books.py#L23-L34).
From here, you can [trigger another action/wizard](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/library/wizard/select_books.py#L26-L34) or simply [stop](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/openacademy/wizard/add_attendee.py#L24-L27).


## Extra Views:

### Statusbar
Statusbar: sometimes you can act on a certain model which moves it from one state to another. For example books in library can be from stages: draft->rented->returned/lost. 

All these are captured by ["state"](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/library/models/rental.py#L30) field on model in a selection format. You can show it on [header](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/library/views/rental_views.xml#L25-L30) with field using widget="statusbar". You can prepare the smart buttons where each will button press may execute a [function](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/library/models/rental.py#L42-L55) which is responsible in handling some state changes and additional operations.

## Icons w/ info:
Declarared inside [button_box](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/library/views/book_views.xml#L71-L82) before the sheet. Can also embed button that triggers another [action](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/library/models/book.py#L35-L46).