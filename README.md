# MobileStore

An online mobile phone store with a product catalogue, detailed spec sheets, a shopping cart, checkout and an order-management back office.

![PHP](https://img.shields.io/badge/PHP-5.x-777BB4?logo=php&logoColor=white)
![CodeIgniter](https://img.shields.io/badge/CodeIgniter-2.1.4-EF4223?logo=codeigniter&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![RedBeanPHP](https://img.shields.io/badge/ORM-RedBeanPHP-B22222)
![Bootstrap](https://img.shields.io/badge/Bootstrap-3%20%2F%20SB%20Admin%202-7952B3?logo=bootstrap&logoColor=white)
![jQuery](https://img.shields.io/badge/jQuery-0769AD?logo=jquery&logoColor=white)

## Overview

MobileStore is a 2015 e-commerce web application, built as a final-year B.E. (Computer Science) major project under RGPV, Bhopal. The project report is included as `Mobile store_Project_Report.docx`. It started from my CodeIgniter ERP skeleton (see [ECApp](https://github.com/accessallow/ECApp)) and swaps the retail back office for a customer-facing storefront. Its domain models use the **RedBeanPHP** ORM.

## Features

**Storefront**
- Catalogue of phones, plus a product page with an image gallery (jQuery elevateZoom for zooming).
- Highlighted "star features", key features and grouped specifications (category, name, value) on each phone.
- Search by phone name.
- Shopping cart built on CodeIgniter's Cart library: add, update quantities, remove.
- Checkout that saves the customer's details and creates an order with line items.

**Admin (SB Admin 2 theme)**
- Add, edit and delete phones, their star features and their specifications.
- Image uploads for each phone.
- Order list, order detail view and order status updates.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | PHP, CodeIgniter 2.1.4 |
| ORM | RedBeanPHP (loaded through `application/libraries/rb.php`) alongside CodeIgniter Active Record |
| Database | MySQL (`mobile`, `starspecs`, `keyspecs`, `specifications`, `customers`, `orders`, `order_detail`, ...) |
| Frontend | Bootstrap 3, SB Admin 2, jQuery / jQuery UI, elevateZoom, DataTables |

## Project Structure

```
application/
  controllers/  Mobile (storefront + catalogue admin), cart, billing (checkout), Order, FileUpload
  libraries/    rb.php - boots RedBeanPHP from the CodeIgniter DB config
  models/       mobile_model, order_model (RedBean), billing_model, cart_model, upload_model
  views/        mobile/ (storefront, specs page, cart, billing), order/, template/sb-admin/
  sql/          reference queries (order totals, order lines)
document/       RedBean PHP.pptx - presentation on the ORM
```

## Getting Started

**Prerequisites:** PHP 5.x, MySQL, Apache (XAMPP/WAMP).

1. Clone into `htdocs/MobileStore` (matches the default `URL` in `application/config/constants.php`).
2. Create a MySQL database and set its credentials in `application/config/database.php`. RedBeanPHP creates the tables it manages on first write, in its default fluid mode. The customer, order and order-detail tables used by checkout need to exist, because no full dump is included.
3. Open `http://localhost/MobileStore/` (the default controller is `Mobile`).

## Author

Built by [Pankaj Tiwari](https://github.com/accessallow) · [Portfolio](https://accessallow.github.io)
