# DharmikVibes Wellness

![DharmikVibes Wellness icon](assets/icon.png)

Find spiritual journeys and retreats in India, Bhutan and Ladakh from [wellness.dharmikvibes.com](https://wellness.dharmikvibes.com): yatras, residential and Ayurveda retreats, experiences and group sessions.

**Server:** `https://wellness.dharmikvibes.com/mcp/full` (remote, Streamable HTTP, no sign-in)

## Set up

In Claude, open Settings > Connectors > Add custom connector, paste the server address and add it. No account is needed.

In Claude Code, add it as a plugin, which also installs three skills:

```
/plugin marketplace add lyksingh-spec/dharmikvibes-mcp
/plugin install dharmikvibes-wellness --marketplace lyksingh-spec/dharmikvibes-mcp
```

## Try it

- Suggest a 7 day retreat in Rishikesh with yoga and Ganga aarti. What does it cost?
- What is included in the Kovalam Ayurveda Retreat?
- Plan a calm temple trip to Ayodhya for my parents.
- Which retreats can I book on the website?

## Tools (all read-only)

| Tool | What it does |
|---|---|
| `search` | Searches trips, help pages and articles |
| `fetch` | Full text of one page, with its link |
| `list_trips` | Every trip with place, length, published price and how it is booked |
| `get_trip_details` | One trip: itinerary, inclusions, exclusions and booking |
| `booking_contact` | WhatsApp number, email and enquiry page |
| `list_travel_articles` | Recent articles from the DharmikVibes blog |

## Good to know

- Prices are in INR and shown as published: from-prices, indicative prices and prices on enquiry.
- The connector cannot book or take payment. Some trips can be booked on their own website page; the rest are arranged on WhatsApp or email.
- It gives no medical advice. Ayurveda and wellness programmes do not replace medical care. Please do not type health details into a search.

## If something goes wrong

- "Not found in this app": search again and use an id from the results.
- "The retreats catalogue could not be read just now": try again in a minute.
- Still stuck, or a security concern: hi@dharmikvibes.com.

Privacy: https://wellness.dharmikvibes.com/mcp/full/privacy · Terms: https://dharmikvibes.com/terms-conditions · Run by DIVVIB LIFESTYLE PRIVATE LIMITED (DharmikVibes), Gurugram, India.
