References:
[_Models_](https://www.odoo.com/documentation/13.0/reference/orm.html#models), [_Fields](https://www.odoo.com/documentation/13.0/reference/orm.html#basic-fields), [_Relational_](https://www.odoo.com/documentation/13.0/reference/orm.html#relational-fields)

## Models and Fields

Defines the "objects" that are involved in modules. Can think of models just like database tables and fields are the table columns (depending on whether or not they are stored). 

Example of [Model](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/library/models/book.py#L22-L51) and [Fields](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/library/models/book.py#L28-L33).

## Relational Fields

Relational fields are something like a foreign key. These fields are filled in with some information that refers to the field of another table. The choice of relational can be Many2one, One2many, Many2many
- [Many2one](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/library/models/rental.py#L15): for example in a library, a user can rent multiple times, which means that there is a Many2one relation between the rental and customers.
- One2many: For example, a book can have multiple copies. When declaring One2many, you need to have reference on the many table. For example [Book](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/library/models/book.py#L18) -> [Copies](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/library/models/book.py#L28).
- Many2many: A book can have multiple authors. At the same time, authors can be writing multiple books. [Code](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/library/models/book.py#L12).


