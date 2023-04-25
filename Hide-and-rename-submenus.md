1. Go to the modules and look for the id.
1. Create a new file and add the redord linked to the id [module_name].[menu_id]
1. Add it to the manifest

`
<?xml version="1.0" encoding="utf-8"?>
<odoo>

        <!-- Renombrar opción de submenú -->
        <record id="pos_loyalty.menu_gift_ewallet_type_config" model="ir.ui.menu">
                <field name="name">Vouchers</field>
        </record>        
        <!-- Ocultar una opción de un submenú -->
        <record id="pos_loyalty.menu_discount_loyalty_type_config" model="ir.ui.menu">
                <field name="active">0</field>
        </record>
        
</odoo>
`