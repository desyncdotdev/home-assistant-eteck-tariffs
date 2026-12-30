<p align="center">
   <img width="982" height="337" alt="Ye-KVuzPoajF21V9" src="https://github.com/user-attachments/assets/fc7beb22-de58-4d44-b06a-3e9e17d99f61" />
</p>

# Eteck Tariffs for Home Assistant

Home Assistant integration that exposes the tariffs of your
[Eteck](https://www.eteck.nl) heat network as sensors, so you can use them on
dashboards and as price entities in the Energy dashboard.

Eteck publishes a fixed tariff sheet per project per year. Those values live in
[`custom_components/eteck/tariffs.yaml`](custom_components/eteck/tariffs.yaml);
nothing is fetched from the internet.

> This is a community project and is not affiliated with or endorsed by Eteck.

## Supported projects

| Project | Years |
| --- | --- |
| Keijzershof en Tuindershof, Pijnacker-Nootdorp | 2026, 2027 |
| OKU House, Amsterdam (woningen) | 2026, 2027 |

Is your project or a new year missing? Adding it is a small YAML change, see
[CONTRIBUTING.md](.github/CONTRIBUTING.md).

## Installation

Use the Marketplace on Home Assistant 2026.11 and newer, or
[HACS](https://hacs.xyz) on older versions. The button works for both.

[![Open this repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=desyncdotdev&repository=home-assistant-eteck-tariffs&category=integration)

1. Click the button, or go to **Settings → Marketplace** (or open HACS) and
   search for **Eteck Tariffs**.
2. Install it, then restart Home Assistant if asked.
3. Go to **Settings → Devices & services → Add integration**, search for
   **Eteck Tariffs** and choose your project.

## Sensors

All amounts are in EUR including VAT. Only the sensors your project has tariffs
for are created.

| Sensor | Unit | Tariff sheet |
| --- | --- | --- |
| Heat pump rental per month | EUR | Gebruik Warmtepomp/Afleverset |
| Metering fee per month | EUR | Meettarief |
| Fixed costs cooling per month | EUR | Vaste kosten Koude |
| Fixed costs heating per month | EUR | Vaste kosten Warmte |
| Total fixed costs per month | EUR | Sum of the above |
| Accumulated … (one per fixed cost, plus the total) | EUR | The fixed costs charged so far |
| Heating price | EUR/GJ | Levering ruimteverwarming (en opwarming tapwater) per GJ |
| Hot water price | EUR/m³ | Opwarming tapwater per m³ |

## Cost calculations

- **Heating price** and **Hot water price** can be picked in the Energy
  dashboard as *Use an entity with current price* for your heat meter and your
  hot water meter. Home Assistant converts the price if your heat meter reports
  in kWh or MJ instead of GJ.
- The **Accumulated …** sensors are running totals in EUR: one for every fixed
  cost and one for all of them together, so you can pick the ones that apply to
  you. They start at 0 when you add the integration and grow every hour by that
  hour's share of the monthly amount, so each calendar month adds exactly the
  monthly amount. Time that
  Home Assistant was not running is caught up on start. Use them in statistics
  cards, utility meters and templates.

The sensors follow the calendar year and switch to the new tariffs on 1 January.
If the new year has not been added yet, the latest known tariffs stay in use,
the `tariff_year` attribute shows which year they are from, and a repair
notification is raised.

A tariff that is not on the sheet of the current year is unavailable. For
example, some sheets have one price per GJ for heating and hot water together:
**Heating price** then covers both and **Hot water price** is unavailable.

## Development

Tooling is managed with [mise](https://mise.jdx.dev):

```sh
mise install      # Python and uv
mise run test     # tests, including validation of tariffs.yaml
mise run lint     # ruff
mise run format
```

Commits follow [Conventional Commits](https://www.conventionalcommits.org);
releases are cut by [release-please](https://github.com/googleapis/release-please).
