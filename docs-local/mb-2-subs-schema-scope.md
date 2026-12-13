---
title: "mb-2-subs-schema-scope"
updated: "2026-12-13"
doc-id: "mb-80d90755"
---
# Mybizz-Subs — Schema Scope

The schema of every Mybizz application is held once, in [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md) in `project-library-global`. This document records which of its tables and columns Mybizz-Subs applies. The selection follows the features Mybizz-Subs takes from the suite feature register (`project-library-global/project-suite-scope/mybizz-feature-register.md`).

**Tables applied:** 105

A table with listed columns applies only those columns; every other table is applied with all of its columns.

| Group | Table | Columns applied |
|---|---|---|
| Core and Configuration | `activity_log` | All columns |
| Core and Configuration | `business_profile` | `business_name`, `description`, `tagline`, `logo`, `business_logo`, `contact_email`, `phone`, `website_url`, `address_line_1`, `address_line_2`, `city`, `country`, `postal_code`, `timezone`, `system_currency`, `app_language`, `trade`, `entity_type`, `social_facebook`, `social_instagram`, `social_x`, `social_linkedin`, `accreditations`, `google_maps_embed_url`, `home_video_url`, `home_video_type`, `services_video_url`, `services_video_type`, `palette`, `palette_updated_at`, `homepage_template`, `blog_list_view`, `enable_comments`, `tax_country`, `home_tax_registered`, `rate_source`, `rate_timing`, `storefront_currency_mode`, `storefront_currency`, `storefront_rounding`, `storefront_margin_percent`, `tax_label`, `tax_registration_number`, `default_payment_terms_days`, `cancellation_window_hours`, `onboarding_status`, `onboarding_completed`, `onboarding_completed_at`, `legal_compliance_enabled`, `referral_banner_in_emails`, `referral_badge_on`, `referral_popup_on`, `legal_compliance_enabled_at`, `legal_ack_accepted`, `legal_ack_accepted_at`, `data_governance_ack_accepted`, `data_governance_ack_accepted_at`, `created_at`, `updated_at`, `metadata` |
| Core and Configuration | `config` | `key`, `value`, `category`, `created_at`, `updated_at`, `updated_by`, `marketing_enabled`, `blog_enabled`, `home_config`, `invoice_sequence`, `quote_sequence`, `booking_sequence`, `order_sequence`, `r2_bucket`, `mgmt_endpoint`, `ses`, `demo_mode`, `legal_versions` |
| Core and Configuration | `email_config` | All columns |
| Core and Configuration | `files` | All columns |
| Core and Configuration | `payment_config` | All columns |
| Core and Configuration | `rate_limits` | All columns |
| Core and Configuration | `sample_rows` | All columns |
| Core and Configuration | `theme_config` | All columns |
| Core and Configuration | `users` | All columns |
| Core and Configuration | `vault` | All columns |
| Core and Configuration | `ai_usage` | All columns |
| Services and Bookings | `services` | `service_id`, `name`, `slug`, `description`, `category`, `pricing_model`, `price`, `duration_minutes`, `hourly_rate`, `practitioners`, `meeting_types`, `travel_buffer_minutes`, `buffer_minutes`, `is_group`, `required_resources`, `payment_option`, `deposit_amount`, `tax_code`, `free_cancel_hours`, `refund_percentage`, `no_show_forfeit_deposit`, `payment_terms_days`, `intake_schema_id`, `images`, `video_url`, `video_type`, `is_active`, `created_at`, `updated_at`, `metadata` |
| Services and Bookings | `resources` | All columns |
| Services and Bookings | `group_sessions` | All columns |
| Services and Bookings | `availability_rules` | All columns |
| Services and Bookings | `availability_exceptions` | All columns |
| Services and Bookings | `booking_metadata_schemas` | All columns |
| Services and Bookings | `bookings` | All columns |
| Services and Bookings | `recurring_series` | All columns |
| Services and Bookings | `calendar_connections` | All columns |
| Finance | `invoice` | All columns |
| Finance | `invoice_items` | All columns |
| Finance | `credit_notes` | All columns |
| Finance | `credit_note_items` | All columns |
| Finance | `payments` | All columns |
| Finance | `exchange_rates` | All columns |
| Finance | `financial_audit_log` | All columns |
| Finance | `expenses` | All columns |
| Finance | `expense_categories` | All columns |
| CRM and Marketing | `contacts` | `contact_id`, `first_name`, `last_name`, `email`, `phone`, `company_id`, `address`, `status`, `lifecycle_stage`, `source`, `tags`, `total_spent`, `total_transactions`, `average_order_value`, `last_contact_date`, `email_opt_out`, `internal_notes`, `pay_on_invoice_allowed`, `payment_terms_days`, `preferences`, `date_added`, `created_at`, `updated_at`, `metadata` |
| CRM and Marketing | `contact_counter` | All columns |
| CRM and Marketing | `contact_events` | All columns |
| CRM and Marketing | `contact_submissions` | All columns |
| CRM and Marketing | `segments` | All columns |
| CRM and Marketing | `tasks` | All columns |
| CRM and Marketing | `leads` | `lead_id`, `email`, `name`, `phone`, `source`, `landing_page_id`, `capture_id`, `converted_to_contact_id`, `status`, `captured_at`, `stage`, `service_id`, `summary`, `assigned_to_id`, `next_action`, `next_action_at`, `created_at`, `updated_at`, `metadata` |
| CRM and Marketing | `lead_captures` | All columns |
| CRM and Marketing | `email_campaigns` | All columns |
| CRM and Marketing | `contact_campaigns` | All columns |
| CRM and Marketing | `automation_rules` | All columns |
| CRM and Marketing | `automation_runs` | All columns |
| Sales | `companies` | All columns |
| Sales | `deals` | All columns |
| Sales | `quotes` | All columns |
| Sales | `quote_items` | All columns |
| Email and Webhooks | `email_templates` | All columns |
| Email and Webhooks | `email_log` | All columns |
| Email and Webhooks | `webhook_log` | All columns |
| Email and Webhooks | `email_addresses` | All columns |
| Email and Webhooks | `email_messages` | All columns |
| Email and Webhooks | `email_suppressions` | All columns |
| Content and Policy | `blog_categories` | All columns |
| Content and Policy | `blog_posts` | All columns |
| Content and Policy | `blog_comments` | All columns |
| Content and Policy | `landing_pages` | All columns |
| Content and Policy | `pages` | All columns |
| Content and Policy | `privacy_policy` | All columns |
| Content and Policy | `t_and_c` | All columns |
| Content and Policy | `cookie_policy` | All columns |
| Content and Policy | `consents` | All columns |
| Reviews | `reviews` | All columns |
| Reviews | `testimonials` | All columns |
| Summary and Health | `daily_summary` | `date`, `total_revenue`, `revenue_by_service`, `booking_count`, `new_contacts`, `created_at`, `updated_at` |
| Summary and Health | `service_performance` | All columns |
| Summary and Health | `practitioner_performance` | All columns |
| Summary and Health | `campaign_metrics` | All columns |
| Summary and Health | `health_log` | All columns |
| Summary and Health | `error_log` | All columns |
| Summary and Health | `plan_summary` | All columns |
| Notifications | `notifications` | All columns |
| Notifications | `user_preferences` | All columns |
| Notifications | `delivery_logs` | All columns |
| Shop Settings | `shop_settings` | `shop_open`, `sells_to`, `governing_law_country`, `default_stock_location_id`, `low_stock_threshold`, `digital_download_limit`, `digital_link_days`, `order_confirmation_note`, `created_at`, `updated_at` |
| Shop Settings | `shop_counters` | All columns |
| Shop Settings | `courier_connections` | All columns |
| Catalogue | `products` | `title`, `handle`, `subtitle`, `description`, `kind`, `status`, `brand`, `category_ids`, `collection_id`, `tags`, `thumbnail_id`, `tax_code`, `seo_title`, `seo_description`, `featured`, `sort_order`, `published_at`, `created_at`, `updated_at`, `metadata` |
| Catalogue | `product_options` | All columns |
| Catalogue | `product_option_values` | All columns |
| Catalogue | `product_variants` | All columns |
| Catalogue | `product_images` | All columns |
| Catalogue | `product_categories` | All columns |
| Catalogue | `product_collections` | All columns |
| Stock | `stock_locations` | All columns |
| Stock | `stock_levels` | All columns |
| Stock | `stock_reservations` | `variant_id`, `location_id`, `quantity`, `order_item_id`, `status`, `expires_at`, `created_at`, `updated_at` |
| Stock | `stock_movements` | `variant_id`, `location_id`, `change`, `reason`, `order_item_id`, `shipment_id`, `note`, `user_id`, `created_at` |
| Zones, Tax and Delivery | `sales_zones` | All columns |
| Zones, Tax and Delivery | `consumer_rule_sets` | All columns |
| Zones, Tax and Delivery | `shipping_options` | All columns |
| Orders | `shop_orders` | `order_number`, `contact_id`, `email`, `channel`, `buyer_type`, `status`, `payment_status`, `fulfilment_status`, `shipping_address`, `billing_address`, `zone_id`, `currency`, `shipping_option_id`, `shipping_name`, `prices_include_tax`, `items_subtotal`, `shipping_total`, `tax_total`, `total`, `refunded_total`, `system_amount`, `tax_reference`, `consumer_rule_set_id`, `digital_waiver_accepted_at`, `payment_ids`, `invoice_ids`, `credit_note_ids`, `customer_note`, `internal_note`, `created_by`, `placed_at`, `completed_at`, `cancelled_at`, `cancel_reason`, `created_at`, `updated_at`, `metadata` |
| Orders | `order_items` | `order_id`, `variant_id`, `product_title`, `variant_title`, `sku`, `kind`, `quantity`, `unit_price`, `tax_code`, `tax_rate`, `tax_amount`, `line_total`, `shipped_quantity`, `download_count`, `download_expires_at`, `created_at`, `updated_at` |
| Orders | `order_disputes` | All columns |
| Shipments | `shipments` | All columns |
| Shipments | `shipment_items` | All columns |
| Subscriptions | `membership_plans` | All columns |
| Subscriptions | `memberships` | All columns |
| Subscriptions | `membership_events` | All columns |
| Subscriptions | `membership_charges` | All columns |
| Subscriptions | `box_contents` | All columns |
| Subscriptions | `member_content` | All columns |
| Subscriptions | `courses` | All columns |
| Subscriptions | `course_lessons` | All columns |
| Subscriptions | `lesson_progress` | All columns |
| Subscriptions | `member_checkins` | All columns |

---

*End of `mb-2-subs-schema-scope`*
