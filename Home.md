Welcome to the Magento2-Notes wiki!
Bug: Magento2里面checkout模块etc文件里面，有个events.xml，把这个文件拷贝覆盖到webrest_api里面的events.xml
Fix: 
	Check php.ini, comment out/enable extention = php_openssl.dll
Run setup:upgrade
# Set up Magento2
	1. Download wamp64
	2. Import sqldata
	3. Edit env file
	4. Edit apach->httpd->vhosts.conf
# Commands
	
	Php bin/magento setup:static-content:deploy
	Php bin/magento setup:upgrade
	Php bin/magento indexer:reindex;
	Php bin/magento setup:di:cimpile
	Php bin/magento setup:upgrade
	Php bin/magento module:status
	Php bin/magento cache:clean

If edit CMS Page, need update, run setup:upgrade

If 503 service, try run maintaince:disable, then reinstall magento

If memory short in magento, try run php -dmemory_limit = 512M bin/magento setup:static-content:deploy

When installing magento, if there is the error of no static permission, try to create static folder in the pub foler.

Magento is letter sensitive, path name too.

If there is the error of object not created, it might be caused by folder permission. Go to var foler generation folter, di folder. Run setup:update

Any php updated need clear generated folder; any less update, need clear the pub/static/css and view_processed folder

Add external css in the cms page, change page_layout.xsd
<?xml version="1.0" encoding="UTF-8"?>
<!--
/**
 * Copyright © Magento, Inc. All rights reserved.
 * See COPYING.txt for license details.
 */
-->
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
    <xs:include schemaLocation="urn:magento:framework:View/Layout/etc/elements.xsd"/>
        <xs:include schemaLocation="urn:magento:framework:View/Layout/etc/html.xsd"/>
    <xs:include schemaLocation="urn:magento:framework:View/Layout/etc/head.xsd"/>
    <xs:include schemaLocation="urn:magento:framework:View/Layout/etc/body.xsd"/>

    <xs:complexType name="pageLayoutType">
        <xs:sequence minOccurs="0" maxOccurs="unbounded">
            <xs:element ref="referenceContainer" minOccurs="0" maxOccurs="unbounded"/>
            <xs:element name="container" type="containerType" minOccurs="0" maxOccurs="unbounded"/>
            <xs:element ref="update" minOccurs="0" maxOccurs="unbounded"/>
            <xs:element ref="move" minOccurs="0" maxOccurs="unbounded"/>
            <xs:element name="html" type="htmlType" minOccurs="0" maxOccurs="unbounded"/>
            <xs:element name="head" type="headType" minOccurs="0" maxOccurs="unbounded"/>
            <xs:element name="body" type="bodyType" minOccurs="0" maxOccurs="unbounded"/>
        </xs:sequence>
    </xs:complexType>

    <xs:element name="layout" type="pageLayoutType">
        <xs:unique name="containerKey">
            <xs:selector xpath=".//container"/>
            <xs:field xpath="@name"/>
        </xs:unique>
    </xs:element>
</xs:schema>

看module的模块名,例如module-theme里面的模块名就是 module-theme/etc/module.xml里面的<module name="Magento_Theme">，在自己的模块文件名

Get media in phtml path

1. $objectManager = \Magento\Framework\App\ObjectManager::getInstance();
2. $storeManager = $objectManager->get('\Magento\Store\Model\StoreManagerInterface');
3. var mediaurl = "<?php echo $storeManager->getStore()->getBaseUrl(\Magento\Framework\UrlInterface::URL_TYPE_MEDIA); ?>";

Sometime the page can't be render check the setup_module version matches the code version, usually the error reports indicate the compose install

Debug 503 
php bin/magento maintenance:enable, it goes to pub/error/503.phtml
Debug 404: 404  goes to the CMS Conteng Page

# New Theme

After create the theme folder in app/design, then update the xml and registionation.php.

Then go to the magento admin to set the theme
Content > Configuration

# Magento Component JS
1. {
2.         "*": {
3.           "Magento_Ui/js/core/app":{
4.             "components": {
5.               "checkout_quantity":{
6.                 "component":"Magento_Checkout/js/changeQty",
7.                 "config":{
8.                     "item_id":"<?= /* @escapeNotVerified */ $_item->getId() ?>",
9.                     "item_value":"<?= /* @escapeNotVerified */ $block->getQty() ?>"
10.                     }
11.               }
12.             }
13.           },
14.           "Magento_Checkout/js/updateQty":{}
15.         }
    }
# Mangento default error message
'Magento_Customer/js/customer-data':
      customerData.set('messages',{
        messages:[{
            type:'error',
            text:'wrong connection'
        }]
# Add css into phtml
在对应的xml里面，写 <head><css src="css/quickorder.css"/></head>

<?xml version="1.0"?>
<!--
/**
 * Copyright © 2013-2017 Magento, Inc. All rights reserved.
 * See COPYING.txt for license details.
 */
-->
<page layout="1column" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:View/Layout/etc/page_configuration.xsd">
    <head>
        <css src="Cimpress_Product::css/bootstrap.min.css" />
        <css src="Cimpress_Product::css/dcl.css" />
        <css src="Cimpress_Product::css/designstyle.css" />
        <css src="Cimpress_Product::css/config.css" />
        <css src="Cimpress_Product::css/threesixty.css" />        
    </head>
    <body>
        <referenceBlock name="content.aside" remove="true" />
        <referenceBlock name="product.info.details" remove="true" />
        <referenceBlock name="product.info.media"  remove="true" />
        <referenceBlock name="product.info.options.wrapper" remove="true"/>
        <referenceBlock name="product.info.addtocart.additional"  remove="true"/>
        <referenceContainer name="product.info.main"  htmlClass="hidden" />

        <!--<referenceBlock name="product.info.addtocart.additional"  template="Cimpress_Product::cimpress/addtocart.phtml" />-->
        <referenceContainer name="product.info.extrahint" remove="true"/>
        <referenceBlock name="page.main.title" remove="true"/>
        <referenceBlock name="product.info.review" remove="true" />
        <referenceContainer name="product.info.price" remove="true" />
        <referenceBlock name="product.info" template="Cimpress_Product::cimpress/form.phtml" >
            <block class="Cimpress\Product\Block\Hiddenform" name="hiddenform" as="hiddenform" template="cimpress/hiddenform.phtml" />
        </referenceBlock>/>

        <referenceContainer name="content">
<!--            <block class="Magento\Cms\Block\Block" name="design" before="dcl">
                <arguments>
                    <argument name="block_id" xsi:type="string">design</argument>
                </arguments>
            </block>-->
            <block class="Cimpress\Product\Block\Design" name="dcl" template="cimpress/design.phtml" />
        </referenceContainer>
        <referenceContainer name="header.container">
            <container name="header-wrapper" label="Page Header" as="header-wrapper" htmlTag="div" htmlClass="header content">
                <referenceBlock name="logo" remove="true"/>
                <!--<block class="Cimpress\Product\Block\Html\HomeButton" name="homebutton" as="homebutton" template="cimpress/homebutton.phtml"/>-->
            </container>
        </referenceContainer>

    </body>
</page>

# xml写当前目录
<block class="Magento\Framework\View\Element\Template" name="advanced-search-link" template="Magento_CatalogSearch::advanced/link.phtml" />

# Add css and js in the cms
在cms page里面的Design > Layout Update XML 
写 
<head>
<css src="css/swiper.min.css"/>
<script src="js/swiper.min.js" />

</head>
