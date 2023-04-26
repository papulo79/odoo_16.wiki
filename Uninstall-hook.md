1- Add to the __manifest__ the "unhook" key and the script that executes.

```
"uninstall_hook": "uninstall_hook",
```

2- In the same __init__.py add the function

```
from . import models

from odoo.api import Environment, SUPERUSER_ID


def uninstall_hook(cr, registry):
    env = Environment(cr, SUPERUSER_ID, {})
    menu1 = env.ref("pos_module.some_element_id")
    menu2 = env.ref("pos_module.another_element_id
    menu_list = env['ir.ui.menu'].browse([menu1.id, menu2.id])
    for menu in menu_list:
        menu.active = True
```

TIP. Call _env.ref(ID)_ and retrieve the element.