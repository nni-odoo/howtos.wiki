_References: [qweb (templating)](https://www.odoo.com/documentation/13.0/reference/qweb.html), [reports](https://www.odoo.com/documentation/13.0/reference/reports.html)._

Reports are in the form of qweb under the report/ directory for each. They are in [xml](https://github.com/nni-odoo/howtos/blob/main/library/report/copy.xml) format. 

Look into the templating link on how to use some templates under qweb. Generally the method of report is declaring [report](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/library/report/copy.xml#L4-L11) first attaching it to a model. 

Then define the view under a [template](https://github.com/nni-odoo/howtos/blob/abc574a6c58c1eeee41bc73af34fd199f2f46ba4/library/report/copy.xml#L13-L30). A certain format is followed which you can follow.