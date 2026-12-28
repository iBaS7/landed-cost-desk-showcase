<p align="center"><a href="https://landedcostdesk9168.pinet.com"><img src="assets/cover.png" alt="Landed Cost Desk: what will it cost at your door?" width="620"></a></p>

<h1 align="center">Landed Cost Desk</h1>

<p align="center"><b>Your supplier says 5 dollars a piece. This app tells you what that piece costs when it reaches your door.</b></p>

<p align="center">
<a href="https://landedcostdesk9168.pinet.com"><b>Open the app</b></a> (<code>landedcostdesk9168.pinet.com</code> in Pi Browser) &nbsp;·&nbsp;
<a href="https://youtu.be/Yt3dleWNrEg"><b>Watch the demo</b></a> (2:57) &nbsp;·&nbsp;
<a href="https://www.youtube.com/shorts/ga2l2FRV3LU"><b>15-second Short</b></a> &nbsp;·&nbsp;
<a href="#türkçe">Türkçe</a>
</p>

## See it working

<p align="center"><a href="https://youtu.be/Yt3dleWNrEg"><img src="assets/video.jpg" alt="Watch the Landed Cost Desk demo on YouTube, 2:57" width="720"></a></p>

## The problem

After the price come the truck, the ship, the port, customs duty, VAT and the broker. A small importer can easily learn the real unit cost only when the goods are already at the port. Landed Cost Desk answers the question on a phone, before the order.

## What it does

| | |
|---|---|
| **31 destination countries** | In 23 of them the customs duty is looked up by HS code. No code? Search with plain English words |
| **The whole way** | Truck, sea, air and rail, from EXW to DDP, part by part or as one price |
| **Honest numbers** | Each rate is marked as official, secondary or not verified. A cost you leave empty is reported, never counted as zero |
| **Money or Pi** | All in money, all in Pi, or goods in Pi and the rest in money, side by side |
| **Compare and decide** | Up to 40 products, 42 currencies, and up to four calculations next to each other |
| **Ready to send** | An Excel file with working formulas and a Word report, both made on the phone itself |

![Four screens: the start page, a result, the cost in Pi and in money, and the saved list](assets/screens.png)

<sub>The shipments in the pictures are made up.</sub>

![Four more screens: an example result, the Excel and Word report, a comparison and the taxes step](assets/screens-2.png)

## How it feels to use

```mermaid
flowchart LR
  A[Goods] --> B[Transport and costs]
  B --> C[Import taxes]
  C --> D[Real cost per unit]
  D --> E[Compare countries]
  D --> F[Excel and Word reports]
```

**Try it without an account:** tap "Show an example" on the first screen. It makes a new invented shipment each time and costs nothing.

## Privacy

Products, prices and calculations stay on the user's device, not on the server. A report travels inside its own link, so only the people who get the link can read it. No ads.

## Built with

- HTML, CSS and JavaScript, without a framework. The Excel and Word files are also produced without any library
- Serverless backend and database on Cloudflare
- Pi Network: sign-in and payments with the Pi SDK
- English, Türkçe, 한국어, 简体中文, Tiếng Việt, checked by automated tests in a real browser at phone size

One calculation for one country is free. Paid time opens all countries, reports and comparison, and never renews by itself.

## Status

Live on Pi Mainnet. Submitted to the Pi Next hackathon; the result is pending.

**28 December 2026:** the launch posts of all three apps were near the top of the "Hot" feed on Fireside, the social app of the Pi community: Landed Cost Desk 1st, Quote Compass 2nd, Procurement & Supply Chain Terms 4th (seen at 01:57, Türkiye time; the order changes through the day).

## One toolkit, three questions

![The buttons at the end of each app that open the other two](assets/three-apps.png)

Each app ends with a button to the other two. They are separate apps, each with its own sign-in and pricing.

- [Quote Compass](https://github.com/iBaS7/quote-compass-showcase): which quote is the better deal?
- [Procurement & Supply Chain Terms](https://github.com/iBaS7/supply-chain-terms-showcase): what does my supplier call it?
- **Landed Cost Desk**: what will it cost at my door? (this one)

## Source code

Source code is private. All rights reserved. Access is granted only with the owner's permission; request it by [opening an issue in this repository](https://github.com/iBaS7/landed-cost-desk-showcase/issues/new?title=Access%20request).

This repository is a showcase: it holds this page and its pictures, nothing else.

## Türkçe

İthal edilen bir ürünün kapıya geldiğindeki gerçek birim maliyetini, sipariş vermeden önce hesaplayan bir Pi Browser uygulaması. 31 ülke için gümrük vergisi, KDV, navlun ve diğer masrafları birlikte gösterir; 23 ülkede gümrük vergisini HS koduna göre bulur. Boş bırakılan masraf sıfır sayılmaz, sonuçta uyarı olarak görünür. Formüllü Excel ve Word raporu hazırlar. Fiyatlarınız telefonunuzda kalır. Kaynak kod gizlidir; görmek isteyenler bu depoda konu (issue) açarak izin isteyebilir.

---

Results are estimates. Check rates with customs or a licensed broker before you order.

Designed by [Dr. Ali İbrahim Balın](https://ibas7.github.io/), a procurement and supply chain professional, and developed with AI coding assistants. Independent app, not made by the Pi Core Team. Pi is a trademark of PI Community Company.
