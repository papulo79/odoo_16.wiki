1. Go to the modules and look for the id.
1. Create a new file and add the redord linked to the id [module_name].[menu_id]
1. Add it to the manifest

`
<?xml version="1.0" encoding="utf-8"?>
<odoo>

        <!-- Archivo el menú  -->
        <record id="pos_loyalty.menu_gift_ewallet_type_config" model="ir.ui.menu">
                <field name="active">0</field>
        </record>
        
        <!-- Creo uno nuevo igual, con nuevo id  -->
        <menuitem
                id="menu_gift_ewallet_type_config2"
                action="loyalty.loyalty_program_gift_ewallet_action"
                name="Vouchers"
                parent="point_of_sale.pos_config_menu_catalog"
                groups="point_of_sale.group_pos_manager"
                sequence="93"
        />

        <!-- Archivo el menú para que no se vea en la lista  -->
        <record id="pos_loyalty.menu_discount_loyalty_type_config" model="ir.ui.menu">
                <field name="active">0</field>
        </record>

</odoo>
`