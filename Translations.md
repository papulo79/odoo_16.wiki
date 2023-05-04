On python scripts,

```
from odoo import _, api, fields, models


class LoyaltyProgram(models.Model):
    _inherit = "loyalty.program"

    def action_open_loyalty_cards(self):
        action = super().action_open_loyalty_cards()
        # Si es un Vale actualizamos las traducciones
        if self.is_voucher_program:
            action["name"] = action["display_name"] = **_(**"Voucher"**)**
            action["context"]["program_item_name"] = **_(**"Voucher"**)**
        return action
```