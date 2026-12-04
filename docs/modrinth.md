# Modrinth page: TidyShop

Copy the parts below into the Modrinth project form.

**Name:** TidyShop
**Summary (max 256 chars):** A small, safe chest-GUI shop for Paper. Players buy and sell vanilla items for Vault money with simple clicks; nothing can be stolen or duplicated through the menu.
**Categories:** Economy, Management
**Environment:** Server only
**Loaders / versions:** Paper, 26.3
**Dependencies:** Vault (required), an economy plugin such as EssentialsX (required at runtime)

## Description (paste as the project body)

![TidyShop demo](https://raw.githubusercontent.com/mmartis-pixel/TidyShop/main/docs/demo.gif)

TidyShop is a simple shop for servers that don't want to spend an evening configuring one. Players type `/shop`, pick a category and click an item. The price is right there in the tooltip.

## How it works

Left-click buys one, shift+left buys a full stack. Right-click sells one, shift+right sells all of that item in your inventory. That's all there is to learn.

## Nothing gets duped or stolen

Every click and drag inside the menu is cancelled, so nobody can take items out of it. A purchase either goes through completely or not at all, you never end up paying for half a stack. If the economy plugin refuses a payment, the items go back to the player. Renamed, enchanted or damaged items are skipped when selling, so nobody loses their favourite sword by accident. Prices are exact decimals, so 0.1 × 64 really is 6.40.

## Setting it up

Categories, icons, slots and prices go into `config.yml`, which has a comment on every option. All texts, item lore included, are in `messages.yml` with MiniMessage colours. After editing, run `/shop reload`. If something has a typo, only that one entry is skipped and the console tells you which.

## Requirements

Paper 26.3 with Java 25, Vault or VaultUnlocked, and an economy plugin such as EssentialsX.

Permissions: `tidyshop.use` lets everyone open the shop, `tidyshop.admin` lets operators reload it.

## Not there yet

No paging (45 items per category at most), no amount picker, no `/sell` command, no custom items, no per-category permissions and no PlaceholderAPI. If you need one of these, open an issue on GitHub and let me know.
