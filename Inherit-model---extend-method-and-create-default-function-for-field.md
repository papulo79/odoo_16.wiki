1. Inherit a model, extend is_some_boolean field and the set for a default value, a lambda function that returns a value
2. Inherit and extend create function (click on "save" button) and change some creation values before create product at odoo 16 style, multi.

`from odoo import fields, models, api, _


class ModelName(models.Model):
    _inherit = 'model.name
    
    # 1
    is_some_boolean = fields.Boolean(
        'Is some stuff',
        default=lambda self: self._setup_is_some_boolean
    )

    # 1
    def _setup_is_some_boolean(self):
        if self.env.context['field_to_eval'] == 'some_value':
            return True

    # 2
    @api.model_create_multi
    def create(self, vals_list):
        for vals in vals_list:
            if self.env.context["field_to_eval"] == "some_value":
                vals["field_many2many"] = [
                    (6, False, self.env.ref("pos_model.xml_product_id").ids)
                ]
        return super().create(vals_list)
`