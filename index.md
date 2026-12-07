---
layout: cv
# The CV text is in _includes/cv.md, shared with /llms.txt (the Markdown copy for LLMs).

# Structured data (schema.org) telling search engines and AI tools who this page is about.
# It repeats facts from the CV: update the two together.
json_ld:
  "@context": https://schema.org
  "@type": ProfilePage
  url: https://ericproulx.github.io/
  mainEntity:
    "@type": Person
    "@id": "https://ericproulx.github.io/#person"
    name: Eric Proulx
    url: https://ericproulx.github.io/
    image: https://avatars.githubusercontent.com/ericproulx?s=460
    jobTitle: Senior Developer
    description: >-
      Senior Developer at Shopify working on applied AI and developer experience,
      and maintainer of Grape, a Ruby framework for REST-like APIs.
    worksFor:
      "@type": Organization
      name: Shopify
      url: https://www.shopify.com
    address:
      "@type": PostalAddress
      addressLocality: Paris
      addressCountry: FR
    alumniOf:
      - "@type": CollegeOrUniversity
        name: Université Laval
        url: https://www.ulaval.ca
      - "@type": CollegeOrUniversity
        name: Cégep de Lévis
        url: https://www.cegeplevis.ca
      - "@type": Organization
        name: Petal
        alternateName: PetalMD
        url: https://www.petal-health.com/
    knowsAbout:
      - Ruby
      - Ruby on Rails
      - Grape
      - REST APIs
      - Applied AI
      - Model Context Protocol (MCP)
      - Multi-agent workflows
      - Context engineering
      - AI code review
      - Developer experience
      - Python
      - Go
      - TypeScript
      - Google Cloud
      - Terraform
      - Kubernetes
      - Observability
      - Software supply chain security
    knowsLanguage:
      - fr
      - en
    sameAs:
      - https://github.com/ericproulx
      - https://www.linkedin.com/in/eric-proulx-21859337
---

{% assign photo = "https://avatars.githubusercontent.com/" | append: site.github_username %}
<header class="cv-header">
  <img class="cv-photo" src="{{ photo }}?s=140" srcset="{{ photo }}?s=280 2x, {{ photo }}?s=420 3x" width="140" height="140" alt="Portrait of Eric Proulx">
  <div>
    <h1 class="cv-name">Eric Proulx</h1>
    <p class="cv-tagline">Senior Developer at Shopify · Applied AI &amp; developer experience · Maintainer of Grape</p>
    <ul class="cv-contact">
      <li><i class="fa-solid fa-location-dot" aria-hidden="true"></i>Paris, France</li>
      <li>{% include social.html %}</li>
    </ul>
  </div>
</header>

{% include cv.md %}
