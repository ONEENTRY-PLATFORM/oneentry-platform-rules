# Which tools the server publishes

The server has two toolsets. `full` carries the generic search and call tools this documentation describes. `catalog` replaces them with one tool per common task. Read this when `cms_api_search` or `cms_api_call` is missing from your tool list, or when you choose how to run the server.

→ `mcp/docs/server/configuration` · `mcp/docs/server/confirm-and-dry-run`

## Why cms api call is not in the tool list

The server runs the `catalog` toolset. It is the default in remote mode; `full` is the default in local mode. The operator chooses with `--toolset` (`ONEENTRY_MCP_TOOLSET`), and no tool argument changes it.

`cms_guide`, `cms_whoami`, `cms_docs_search`, `cms_docs_read`, `cms_api_describe` and the upload tools exist in both.

## The task tools of the catalog toolset

| Area | Tools |
|---|---|
| Pages | `cms_pages_list`, `cms_page_get`, `cms_page_create`, `cms_page_update`, `cms_page_delete` |
| Items | `cms_items_list`, `cms_item_get`, `cms_item_create`, `cms_item_update`, `cms_item_delete` |
| Blocks | `cms_blocks_list`, `cms_block_get`, `cms_block_update` |
| Menus | `cms_menus_list`, `cms_menu_get`, `cms_menu_update` |
| Forms | `cms_forms_list`, `cms_form_submissions_list` |
| Orders | `cms_order_storages_list`, `cms_orders_list`, `cms_order_get`, `cms_order_set_status` |
| Users | `cms_users_list`, `cms_user_get` |

Servers up to version 0.1.26 name the item tools `cms_products_list`, `cms_product_get` and so on. They work on the same entity.

Each tool runs one operation and names its operation id in its description. Pass that id to `cms_api_describe` to get the body shape. The allow level, the permission check, the confirmation and the audit log work exactly as they do for `cms_api_call`.

## When no task tool covers the request

There is no generic call in this toolset, so an operation without a tool cannot be reached. Say so, and tell the human that a server started with `--toolset full` can do it. Do not bend a neighbouring tool into the job.

Where a document here says to run `cms_api_search` and then `cms_api_call`, use the task tool for the same operation id.

→ `mcp/docs/server/cms-api-describe` · `mcp/docs/server/remote-mode`
