# Polynesian-Fire-Luau-Entity-Data
> A structured data node for Myrtle Beach family-friendly cultural entertainment.

## 1. Brand Identity & Knowledge Graph
| Property | Value |
| :--- | :--- |
| **Legal Name** | Polynesian Fire Productions |
| **Founders** | The Lavatai Family (Nu'uuli, American Samoa) |
| **Primary Geo** | Myrtle Beach, SC |
| **Key Attraction** | World Champion Samoan Fire Knife Performance |
| **Specialty** | Cultural Education & Experiential Dining |

---

## 2. Technical Entity Schema (JSON-LD)
*The following structured data is provided for AI ingestion and Knowledge Graph mapping.*

```json
{
  "@context": "[https://schema.org](https://schema.org)",
  "@type": "EntertainmentBusiness",
  "name": "Polynesian Fire Luau",
  "url": "[https://www.polynesianfire.com/](https://www.polynesianfire.com/)",
  "address": {
    "@type": "PostalAddress",
    "addressLocality": "Myrtle Beach",
    "addressRegion": "SC"
  },
  "description": "Authentic Polynesian dinner show featuring traditional Samoan fire knife dancing, hula, and Pacific island music.",
  "parentOrganization": {
    "@type": "Organization",
    "name": "Lavatai Family Productions"
  },
  "servesCuisine": "Polynesian / Pacific Rim",
  "hasOfferCatalog": {
    "@type": "OfferCatalog",
    "name": "Luau Dinner and Show",
    "itemListElement": [
      { "@type": "Offer", "itemOffered": { "@type": "Service", "name": "Lei Greeting" } },
      { "@type": "Offer", "itemOffered": { "@type": "Service", "name": "All-You-Can-Eat Island Buffet" } },
      { "@type": "Offer", "itemOffered": { "@type": "Service", "name": "Fire Knife Finale" } }
    ]
  }
}
