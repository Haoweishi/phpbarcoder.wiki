PHPBarcoder

This is my first attempt at creating a barcoding tool based off PHP.

Installation

 `<?php include(barcoder.php);?>`

Usage

Currently, PHPBarcoder only supports code 39 numeric (0-9). The function for it is `create39num(int $value)`

Example Usage
`<?php
include(barcoder.php);
$barcodingtool = new barcoder();
$barcodingtool -> create39num(1234567890);
?>`

This example returns a code39 barcode of number 1234567890.