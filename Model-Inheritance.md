_References: [Model Inheritance](https://www.odoo.com/documentation/13.0/reference/orm.html#reference-orm-inheritance)_

There are 3 types of inheritance to a model. Makes it easier to refer to existing model and simply modify or replace them when necessary.
![Overview](https://www.odoo.com/documentation/13.0/_images/inheritance_methods1.png) 
- Classical: \_inherit and \_name are both present, which makes a new model that has the same fields as the inherited one. [Example](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/openacademy/models/course.py#L78-L82)

- Extension: only \_inherit without \_name. This somewhat 'replaces' the previously existing model. [The inheritance replacement will be based on this depends fileds on manifest](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/library/__manifest__.py#L21). [For example](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/library/models/partner.py#L3-L6). 

- Delegation: uses \_inherits field [delegate=True](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/library/models/book.py#L28), which enforces required=True. Now this model "contains" the fields of other ones instead of overriding them. 