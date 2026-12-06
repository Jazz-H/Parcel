# Parcel

A market-analytics pipeline that turns official public housing data into a view of where a buy-and-hold investor
should buy and whether now is the time.

## Areas

**Market Data**:
The pipeline that builds monthly **Market** metrics from the **Sources** into the **Star Schema**.
_Avoid_: ETL, backend

**Report**:
The Power BI views (Market Ranking, Market Detail, KPI header) built on the **Star Schema**.
_Avoid_: dashboard, BI layer

**Deal Screener**:
A planned (stretch) **Area** that scores individual **Listings** against their **Market**.
_Avoid_: View 4, deal context

## Markets

**Market**:
A metro area the investor tracks, identified by its **CBSA** code and listed in the configuration.
_Avoid_: region, metro, city

**Anchor Market**:
The one **Market** every other is compared against (Charlotte, NC).
_Avoid_: home market, primary market

**CBSA**:
The Census Core-Based Statistical Area code that identifies a **Market** across **Sources**.
_Avoid_: region ID, metro code

## Data

**Source**:
An officially published dataset the pipeline reads (Redfin Data Center, Zillow ZORI); never a scraped page.
_Avoid_: feed, provider, scraper

**Refresh**:
One full run that rebuilds the **Star Schema** from the **Sources** and stamps when it happened.
_Avoid_: sync, update, reload

**Sample**:
The committed copy of the **Star Schema** and its CSV exports, so the **Report** can be built without a **Refresh**.
_Avoid_: fixture, snapshot

**Star Schema**:
The SQLite database: one row per **Market** per month in the market facts, joined to the **Market** and date
dimensions.
_Avoid_: warehouse, DB

**Listing**:
A single property for sale, reserved for the **Deal Screener**.
_Avoid_: deal, property

## Investor metrics

**Rent-to-Price**:
Monthly rent divided by sale price (the "1% rule").
_Avoid_: rent ratio, yield

**Gross Rent Multiplier**:
Sale price divided by annual rent.
_Avoid_: GRM (in prose), price-to-rent

**Estimated Cap Rate**:
Annual rent net of the **Expense Ratio**, divided by sale price.
_Avoid_: cap rate, return

**Expense Ratio**:
The assumed share of rent lost to operating costs (0.45 by default).
_Avoid_: cost ratio, opex

**Market Temperature**:
A blended score of how hot a **Market** is, worked out in the **Report**.
_Avoid_: heat score, momentum
