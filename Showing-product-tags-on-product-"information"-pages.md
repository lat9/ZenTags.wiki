While v2.0.0 of `Zen Tags` provides tag-related information for display in your `product_info` page, it _does not_ provide the changes required for your site's template's update &mdash; those changes are identified in this wiki article.

## Changes for the `responsive_classic` Template
If you are using the built-in `responsive_classic` template (or a clone thereof), edit your site's `/includes/templates/YOUR_TEMPLATE/templates/tpl_product_info_display.php`, adding the tag-related information:
```php
<!--bof Product details list  -->
<?php
//-bof-lat9-Zen Tags  *** 1 of 1 ***
$display_tags = !empty($product_tags_list);
?>
<?php if ($display_tags === true || (($flag_show_product_info_model == 1 and $products_model != '') or ($flag_show_product_info_weight == 1 and $products_weight !=0) or ($flag_show_product_info_quantity == 1) or ($flag_show_product_info_manufacturer == 1 and !empty($manufacturers_name))) ) { ?>
<ul id="productDetailsList">
  <?php echo (($flag_show_product_info_model == 1 and $products_model !='') ? '<li>' . TEXT_PRODUCT_MODEL . $products_model . '</li>' : '') . "\n"; ?>
  <?php echo (($flag_show_product_info_weight == 1 and $products_weight !=0) ? '<li>' . TEXT_PRODUCT_WEIGHT .  $products_weight . TEXT_PRODUCT_WEIGHT_UNIT . '</li>'  : '') . "\n"; ?>
  <?php echo (($flag_show_product_info_quantity == 1) ? '<li>' . $products_quantity . TEXT_PRODUCT_QUANTITY . '</li>'  : '') . "\n"; ?>
  <?php echo (($flag_show_product_info_manufacturer == 1 and !empty($manufacturers_name)) ? '<li>' . TEXT_PRODUCT_MANUFACTURER . $manufacturers_name . '</li>' : '') . "\n"; ?>
  <?php echo (($display_tags === true) ? '<li>' . ZEN_TAG_PRODUCT_TAGS . $product_tags_list . '</li>' : '') . "\n"; ?>
</ul>
<?php
//-eof-lat9-Zen Tags  *** 1 of 1 ***
  }
?>
<!--eof Product details list -->
```

## Changes for the `bootstrap` Template
If you are using the `bootstrap` template (or a clone thereof), edit your site's `/includes/templates/YOUR_TEMPLATE/templates/tpl_product_info_display.php`, adding the tag-related information:

```php
<!--bof Product details list  -->
<?php
$display_product_model = ($flag_show_product_info_model === '1' && $products_model !== '');
$display_product_weight = ($flag_show_product_info_weight === '1' && $products_weight != 0);
$display_product_quantity = ($flag_show_product_info_quantity === '1');
$display_product_manufacturer = ($flag_show_product_info_manufacturer === '1' && !empty($manufacturers_name));

//-bof-lat9-Zen Tags  ** 1 of 1 **
$display_tags = !empty($product_tags_list);
if ($display_tags === true || $display_product_model === true || $display_product_weight === true || $display_product_quantity === true || $display_product_manufacturer === true) { ?>

<ul id="productInfo-productDetailsList" class="productDetailsList list-group mb-3">
  <?php echo (($display_product_model === true) ? '<li class="list-group-item">' . TEXT_PRODUCT_MODEL . $products_model . '</li>' : '') . "\n"; ?>
  <?php echo (($flag_show_product_info_weight == 1 and $products_weight !=0) ? '<li class="list-group-item">' . TEXT_PRODUCT_WEIGHT .  $products_weight . TEXT_PRODUCT_WEIGHT_UNIT . '</li>'  : '') . "\n"; ?>
  <?php echo (($flag_show_product_info_quantity == 1) ? '<li class="list-group-item">' . $products_quantity . TEXT_PRODUCT_QUANTITY . '</li>'  : '') . "\n"; ?>
  <?php echo (($flag_show_product_info_manufacturer == 1 and !empty($manufacturers_name)) ? '<li class="list-group-item">' . TEXT_PRODUCT_MANUFACTURER . $manufacturers_name . '</li>' : '') . "\n"; ?>
  <?php echo (($display_tags === true) ? '<li class="list-group-item">' . ZEN_TAG_PRODUCT_TAGS . $product_tags_list . '</li>' : '') . "\n"; ?>
</ul>
<?php
//-eof-lat9-Zen Tags  ** 1 of 1 **
  }
?>
<!--eof Product details list -->
```