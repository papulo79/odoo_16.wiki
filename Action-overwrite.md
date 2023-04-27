I want to change the name displayed in the views loaded from an action, in this case launched from a menu option.
1- Create a new view with new ID
2- Change the "name" value (ex: Vouchers)
3- Add a <menuitem> pointing to that action.
4- Don't forget to hide the menu option that you want to replace.
5- Create a [uninstall_hook](https://github.com/papulo79/odoo_16/wiki/Uninstall-hook) that restore menus after module uninstall 

```
<?xml version="1.0" encoding="utf-8" ?>
<odoo>
        <record id="loyalty_program_vouchers" model="ir.actions.act_window">
                <field name="name">Vouchers</field>
                <field name="res_model">loyalty.program</field>
                <field name="view_mode">tree,form</field>
                <field name="context">{'menu_type': 'gift_ewallet', 'default_program_type': 'gift_card'}</field>
                <field name="domain">[('program_type', 'in', ('gift_card', 'ewallet'))]</field>
                <field name="help" type="html">
                        <div class="o_loyalty_not_found container">
                                <h1>No vouchers program found.</h1>
                                <p class="lead">Create a new one from scratch, or use one of the templates below.</p>
                        </div>
                </field>
        </record>

        <menuitem
        id="menu_vouchers_type_config"
        action="loyalty_program_vouchers"
        name="Vouchers"
        parent="point_of_sale.pos_config_menu_catalog"
        groups="point_of_sale.group_pos_manager"
        sequence="93"
    />
</odoo>

```