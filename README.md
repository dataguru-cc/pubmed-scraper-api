# PubMed Scraper API

Scrape PubMed with a JSON API. This repo has working Python examples for DataGuru's PubMed scraper APIs: PubMed Article Details and PubMed Article Search.

[DataGuru](https://dataguru.cc) runs the scraping, proxies, retries and parsing, and returns clean JSON. You pay only for successful requests, from $0.0012 per request, out of a prepaid balance: no subscription. New accounts get $1.00 of free credit.

## PubMed APIs

| API | What it returns | Price | Page |
| --- | --- | --- | --- |
| [PubMed Article Details](#pubmed-article-details) | Get a PubMed article's full record, including abstract sections, authors with affiliations and ORCID iDs, journal details, MeSH terms, keywords, chemicals, grants, references, citing articles, DOI and free full-text links. | $0.0022 | [https://dataguru.cc/apis/pubmed-article-details/](https://dataguru.cc/apis/pubmed-article-details/) |
| [PubMed Article Search](#pubmed-article-search) | Search PubMed by keyword and get matching biomedical articles with titles, authors, journal, publication date, abstract, keywords, publication types, DOI and free full-text links. | $0.0012 | [https://dataguru.cc/apis/pubmed-article-search/](https://dataguru.cc/apis/pubmed-article-search/) |

## Quick start

1. Create a free account and an API key at [dashboard.dataguru.cc](https://dashboard.dataguru.cc).
2. Install and run:

```bash
git clone https://github.com/dataguru-cc/pubmed-scraper-api.git
cd pubmed-scraper-api
pip install -r requirements.txt
export DATAGURU_API_KEY="your key"
python examples/sdk_example.py pubmed-article-details
```

## Examples

Every example covers all 2 PubMed APIs. Pass an API name to run just one; with no name each script runs them all, and each call is billed at the price above.

| File | Style | Run |
| --- | --- | --- |
| [`examples/sdk_example.py`](examples/sdk_example.py) | [DataGuru Python SDK](https://github.com/dataguru-cc/dataguru-python) (`pip install dataguru-sdk`), one function per API, saves JSON to `output/` | `python examples/sdk_example.py` |
| [`examples/requests_example.py`](examples/requests_example.py) | Plain `requests`, synchronous | `python examples/requests_example.py` |
| [`examples/async_example.py`](examples/async_example.py) | `asyncio` + `httpx`, concurrent with a limit | `python examples/async_example.py` |
| [`examples/scrapy_spider.py`](examples/scrapy_spider.py) | Scrapy spider, items to JSON/CSV | `scrapy runspider examples/scrapy_spider.py -O pubmed.json` |

All requests use the header `Authorization: Api-Key YOUR_API_KEY`. Errors return `{"success": false, "error": {"code", "message", "request_id"}}`, with HTTP 402 when the balance runs out and 429 (with `Retry-After`) when rate limited. Failed requests are not charged.

## API reference

### PubMed Article Details

Get a PubMed article's full record, including abstract sections, authors with affiliations and ORCID iDs, journal details, MeSH terms, keywords, chemicals, grants, references, citing articles, DOI and free full-text links.

- Endpoint: `POST https://api.dataguru.cc/api/v1/pubmed/articles/details`
- Price: $0.0022 per successful request ($2.20 per 1,000)
- Rate limit: 60 requests/minute
- Page and live playground: https://dataguru.cc/apis/pubmed-article-details/
- Documentation: https://dataguru.cc/documentation/pubmed-article-details/

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `article_url` | string | yes | PubMed article URL (e.g. https://pubmed.ncbi.nlm.nih.gov/31452104/) or the numeric PMID. |

**Response fields:** `pmid`, `title`, `abstract`, `abstract_sections`, `copyright`, `authors`, `journal`, `volume`, `issue`, `pages`, `pub_date`, `pub_date_iso`, `year`, `electronic_pub_date`, `doi`, `pmcid`, `pii`, `publication_types`, `language`, `keywords`, `mesh_terms`, `chemicals`, `grants`, `publication_status`, `history`, `references`, `references_count`, `cited_by_count`, `cited_by`, `url`, `doi_url`, `pmc_url`, `error`, plus `_metadata`

```bash
curl -X POST "https://api.dataguru.cc/api/v1/pubmed/articles/details" \
  -H "Authorization: Api-Key $DATAGURU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"article_url": "https://pubmed.ncbi.nlm.nih.gov/31452104/"}'
```

<details><summary>Response schema</summary>

Values are type placeholders from the API's published schema, not real data.

```json
{
  "pmid": "33301246",
  "title": "Safety and Efficacy of the BNT162b2 mRNA Covid-19 Vaccine.",
  "abstract": "BACKGROUND: Severe acute respiratory syndrome coronavirus 2 (SARS-CoV-2) infection and the resulting coronavirus disease 2019 (Covid-19) have afflicted tens of millions of people in a worldwide pandemic. Safe and effective vaccines are needed urgently.\nMETHODS: In an ongoing multinational, placebo-controlled, observer-blinded, pivotal efficacy trial, we randomly assigned persons 16 years of age…",
  "abstract_sections": [
    {
      "label": "BACKGROUND",
      "text": "Severe acute respiratory syndrome coronavirus 2 (SARS-CoV-2) infection and the resulting coronavirus disease 2019 (Covid-19) have afflicted tens of millions of people in a worldwide pandemic. Safe and effective vaccines are needed urgently."
    },
    {
      "label": "METHODS",
      "text": "In an ongoing multinational, placebo-controlled, observer-blinded, pivotal efficacy trial, we randomly assigned persons 16 years of age or older in a 1:1 ratio to receive two doses, 21 days apart, of either placebo or the BNT162b2 vaccine candidate (30 μg per dose). BNT162b2 is a lipid nanoparticle-formulated, nucleoside-modified RNA vaccine that encodes a prefusion stabilized, membrane-anchored…"
    },
    {
      "label": "RESULTS",
      "text": "A total of 43,548 participants underwent randomization, of whom 43,448 received injections: 21,720 with BNT162b2 and 21,728 with placebo. There were 8 cases of Covid-19 with onset at least 7 days after the second dose among participants assigned to receive BNT162b2 and 162 cases among those assigned to placebo; BNT162b2 was 95% effective in preventing Covid-19 (95% credible interval, 90.3 to…"
    }
  ],
  "copyright": "Copyright © 2020 Massachusetts Medical Society.",
  "authors": [
    {
      "name": "Fernando P Polack",
      "last_name": "Polack",
      "fore_name": "Fernando P",
      "initials": "FP",
      "suffix": "",
      "is_collective": false,
      "affiliations": [
        "From Fundacion INFANT (F.P.P.) and iTrials-Hospital Militar Central (G.P.M.), Buenos Aires; State University of New York, Upstate Medical University, Syracuse (S.J.T.), and Vaccine Research and Development, Pfizer, Pearl River (J.A., A.G., K.A.S., K.K., W.V.K., D.C., P.R.D., K.U.J., W.C.G.) - both in New York; Vaccine Research and Development, Pfizer, Hurley, United Kingdom (N.K., S.L., R.B.)…"
      ],
      "orcid": ""
    },
    {
      "name": "Stephen J Thomas",
      "last_name": "Thomas",
      "fore_name": "Stephen J",
      "initials": "SJ",
      "suffix": "",
      "is_collective": false,
      "affiliations": [
        "From Fundacion INFANT (F.P.P.) and iTrials-Hospital Militar Central (G.P.M.), Buenos Aires; State University of New York, Upstate Medical University, Syracuse (S.J.T.), and Vaccine Research and Development, Pfizer, Pearl River (J.A., A.G., K.A.S., K.K., W.V.K., D.C., P.R.D., K.U.J., W.C.G.) - both in New York; Vaccine Research and Development, Pfizer, Hurley, United Kingdom (N.K., S.L., R.B.)…"
      ],
      "orcid": ""
    },
    {
      "name": "Robert W Frenck Jr",
      "last_name": "Frenck",
      "fore_name": "Robert W",
      "initials": "RW",
      "suffix": "Jr",
      "is_collective": false,
      "affiliations": [
        "From Fundacion INFANT (F.P.P.) and iTrials-Hospital Militar Central (G.P.M.), Buenos Aires; State University of New York, Upstate Medical University, Syracuse (S.J.T.), and Vaccine Research and Development, Pfizer, Pearl River (J.A., A.G., K.A.S., K.K., W.V.K., D.C., P.R.D., K.U.J., W.C.G.) - both in New York; Vaccine Research and Development, Pfizer, Hurley, United Kingdom (N.K., S.L., R.B.)…"
      ],
      "orcid": ""
    }
  ],
  "journal": {
    "title": "The New England journal of medicine",
    "iso_abbreviation": "N Engl J Med",
    "medline_abbreviation": "N Engl J Med",
    "issn_print": "",
    "issn_electronic": "1533-4406",
    "country": "United States",
    "nlm_id": "0255562"
  },
  "volume": "383",
  "issue": "27",
  "pages": "2603-2615",
  "pub_date": "2020 Dec 31",
  "pub_date_iso": "2020-12-31",
  "year": 2020,
  "electronic_pub_date": "2020-12-10",
  "doi": "10.1056/NEJMoa2034577",
  "pmcid": "PMC7745181",
  "pii": "NEJMoa2034577",
  "publication_types": [
    "Clinical Trial, Phase II",
    "Clinical Trial, Phase III",
    "Journal Article",
    "Multicenter Study",
    "Randomized Controlled Trial"
  ],
  "language": [
    "eng"
  ],
  "keywords": [],
  "mesh_terms": [
    {
      "descriptor": "COVID-19",
      "ui": "D000086382",
      "major_topic": true,
      "qualifiers": [
        "immunology",
        "prevention & control"
      ]
    },
    {
      "descriptor": "COVID-19 Vaccines",
      "ui": "D000086663",
      "major_topic": true,
      "qualifiers": [
        "administration & dosage",
        "adverse effects",
        "immunology"
      ]
    },
    {
      "descriptor": "Fatigue",
      "ui": "D005221",
      "major_topic": false,
      "qualifiers": [
        "etiology"
      ]
    }
  ],
  "chemicals": [
    "BNT162 Vaccine",
    "COVID-19 Vaccines",
    "Vaccines, Synthetic",
    "mRNA Vaccines"
  ],
  "grants": [],
  "publication_status": "ppublish",
  "history": {
    "pubmed": "2020-12-11",
    "medline": "2021-01-13",
    "entrez": "2020-12-10",
    "pmc-release": "2020-12-17"
  },
  "references": [
    {
      "citation": "Walsh EE, Frenck RW Jr, Falsey AR, et al. Safety and immunogenicity of two RNA-based Covid-19 vaccine candidates. N Engl J Med. DOI: 10.1056/NEJMoa2027906.",
      "pmid": "33053279",
      "doi": "10.1056/NEJMoa2027906",
      "pmcid": "PMC7583697"
    },
    {
      "citation": "Pardi N, Tuyishime S, Muramatsu H, et al. Expression kinetics of nucleoside-modified mRNA delivered in lipid nanoparticles to mice by various routes. J Control Release 2015;217:345-351.",
      "pmid": "26264835",
      "doi": "",
      "pmcid": "PMC4624045"
    },
    {
      "citation": "Karikó K, Muramatsu H, Welsh FA, et al. Incorporation of pseudouridine into mRNA yields superior nonimmunogenic vector with increased translational capacity and biological stability. Mol Ther 2008;16:1833-1840.",
      "pmid": "18797453",
      "doi": "",
      "pmcid": "PMC2775451"
    }
  ],
  "url": "https://pubmed.ncbi.nlm.nih.gov/33301246/",
  "doi_url": "https://doi.org/10.1056/NEJMoa2034577",
  "pmc_url": "https://pmc.ncbi.nlm.nih.gov/articles/PMC7745181/",
  "cited_by_count": 9193,
  "cited_by": [
    "43086234",
    "43083828",
    "43083802",
    "43083782",
    "43058094"
  ],
  "references_count": 13,
  "_metadata": {
    "request_id": "3f6c1a2e-8b4d-4c1e-9a7f-2d5e6b7c8d9e",
    "execution_time_ms": 842,
    "endpoint": "PubMed Article Details",
    "mode": "live",
    "format": "json",
    "timestamp": "2026-01-01T12:00:00+00:00"
  }
}
```

</details>

### PubMed Article Search

Search PubMed by keyword and get matching biomedical articles with titles, authors, journal, publication date, abstract, keywords, publication types, DOI and free full-text links.

- Endpoint: `POST https://api.dataguru.cc/api/v1/pubmed/articles/search`
- Price: $0.0012 per successful request ($1.20 per 1,000)
- Rate limit: 60 requests/minute
- Page and live playground: https://dataguru.cc/apis/pubmed-article-search/
- Documentation: https://dataguru.cc/documentation/pubmed-article-search/

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | integer | no | Maximum number of results to return (1-100). Default: `20`. |
| `page` | integer | no | Results page (each page holds up to `limit` results). Default: `1`. |
| `query` | string | yes | Search keywords or a PubMed query, e.g. "crispr gene therapy" or "covid-19[ti] AND vaccine". |
| `sort` | string | no | Result order - relevance (best match first) or date (newest first). Default: `relevance`. Allowed: `relevance`, `date`. |
| `year_from` | integer | no | Only return articles published in or after this year, e.g. 2020. |
| `year_to` | integer | no | Only return articles published in or before this year, e.g. 2024. |

**Response fields:** `query`, `query_translation`, `sort`, `page`, `total_results`, `returned_results`, `results`, `error`, plus `_metadata`

```bash
curl -X POST "https://api.dataguru.cc/api/v1/pubmed/articles/search" \
  -H "Authorization: Api-Key $DATAGURU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "crispr gene therapy"}'
```

<details><summary>Response schema</summary>

Values are type placeholders from the API's published schema, not real data.

```json
{
  "query": "crispr gene therapy",
  "query_translation": "(\"clustered regularly interspaced short palindromic repeats\"[MeSH Terms] OR (\"clustered\"[All Fields] AND \"regularly\"[All Fields] AND \"interspaced\"[All Fields] AND \"short\"[All Fields] AND \"palindromic\"[All Fields] AND \"repeats\"[All Fields]) OR \"clustered regularly interspaced short palindromic repeats\"[All Fields] OR \"crispr\"[All Fields] OR \"crisprs\"[All Fields]) AND (\"genetic therapy\"[MeSH Terms]…",
  "sort": "relevance",
  "page": 1,
  "total_results": 11256,
  "returned_results": 20,
  "results": [
    {
      "pmid": "30697727",
      "title": "CRISPR/Cas9 technology as a potent molecular tool for gene therapy.",
      "abstract": "Clustered regularly interspaced short palindromic repeats/CRISPR-associated nuclease 9 (CRISPR-Cas9) is an RNA-guided gene editing tool which offers several advantageous characteristics in comparison with the conventional methods (e.g., zinc finger nucleases and transcription activator-like effector nucleases) such as cost-effectiveness, flexibility, and being easy-to-use. Despite some…",
      "authors": [
        "Ansar Karimian",
        "Khalil Azizian",
        "Hadi Parsian",
        "Sona Rafieian",
        "Vahid Shafiei-Irannejad"
      ],
      "journal": "Journal of cellular physiology",
      "volume": "234",
      "issue": "8",
      "pages": "12267-12277",
      "pub_date": "2019 Aug",
      "pub_date_iso": "2019-08",
      "year": 2019,
      "doi": "10.1002/jcp.27972",
      "pmcid": "PMC13484547",
      "publication_types": [
        "Journal Article",
        "Research Support, Non-U.S. Gov't",
        "Review"
      ],
      "language": [
        "eng"
      ],
      "keywords": [
        "CRISPR-Cas9",
        "cancer treatment",
        "gene therapy",
        "genome editing"
      ],
      "url": "https://pubmed.ncbi.nlm.nih.gov/30697727/",
      "doi_url": "https://doi.org/10.1002/jcp.27972",
      "pmc_url": "https://pmc.ncbi.nlm.nih.gov/articles/PMC13484547/",
      "journal_abbreviation": "J Cell Physiol"
    },
    {
      "pmid": "41366257",
      "title": "Personalized CRISPR knock-in cytokine gene therapy to remodel the tumor microenvironment and enhance CAR T cell therapy in solid tumors.",
      "abstract": "The immunosuppressive tumour microenvironment (TME) remains a central barrier to effective immunotherapy in solid tumours. We present a gene-therapeutic strategy that enables localized remodelling of the TME via tumour-intrinsic cytokine expression. Central to this approach is CancerPAM, a multi-omics bioinformatics pipeline that identifies and ranks patient-specific, tumour-exclusive CRISPR-Cas9…",
      "authors": [
        "Michael Launspach",
        "Julia Macos",
        "Shoaib Afzal",
        "Janik Hohmann",
        "Marc L Appis"
      ],
      "journal": "Nature communications",
      "volume": "16",
      "issue": "1",
      "pages": "10987",
      "pub_date": "2025 Dec 09",
      "pub_date_iso": "2025-12-09",
      "year": 2025,
      "doi": "10.1038/s41467-025-67328-w",
      "pmcid": "PMC12689812",
      "publication_types": [
        "Journal Article"
      ],
      "language": [
        "eng"
      ],
      "keywords": [],
      "url": "https://pubmed.ncbi.nlm.nih.gov/41366257/",
      "doi_url": "https://doi.org/10.1038/s41467-025-67328-w",
      "pmc_url": "https://pmc.ncbi.nlm.nih.gov/articles/PMC12689812/",
      "journal_abbreviation": "Nat Commun"
    },
    {
      "pmid": "40963013",
      "title": "CRISPR activation for SCN2A-related neurodevelopmental disorders.",
      "abstract": "Most neurodevelopmental disorders with single gene diagnoses act via haploinsufficiency, in which only one of the two gene copies is functional1. SCN2A haploinsufficiency is one of the most frequent causes of neurodevelopmental disorder, often presenting with autism spectrum disorder, intellectual disability and, in a subset of children, refractory epilepsy2. Here, using SCN2A haploinsufficiency…",
      "authors": [
        "Serena Tamura",
        "Andrew D Nelson",
        "Perry W E Spratt",
        "Elizabeth C Hamada",
        "Xujia Zhou"
      ],
      "journal": "Nature",
      "volume": "646",
      "issue": "8086",
      "pages": "983-991",
      "pub_date": "2025 Oct",
      "pub_date_iso": "2025-10",
      "year": 2025,
      "doi": "10.1038/s41586-025-09522-w",
      "pmcid": "PMC12581945",
      "publication_types": [
        "Journal Article",
        "Research Support, N.I.H., Extramural",
        "Research Support, Non-U.S. Gov't"
      ],
      "language": [
        "eng"
      ],
      "keywords": [],
      "url": "https://pubmed.ncbi.nlm.nih.gov/40963013/",
      "doi_url": "https://doi.org/10.1038/s41586-025-09522-w",
      "pmc_url": "https://pmc.ncbi.nlm.nih.gov/articles/PMC12581945/",
      "journal_abbreviation": "Nature"
    }
  ],
  "_metadata": {
    "request_id": "3f6c1a2e-8b4d-4c1e-9a7f-2d5e6b7c8d9e",
    "execution_time_ms": 842,
    "endpoint": "PubMed Article Search",
    "mode": "live",
    "format": "json",
    "timestamp": "2026-01-01T12:00:00+00:00"
  }
}
```

</details>

## More

- Python SDK and examples for all DataGuru APIs: [github.com/dataguru-cc/dataguru-python](https://github.com/dataguru-cc/dataguru-python) ([docs](https://dataguru-python.readthedocs.io/))
- Every API, with a live playground: [https://dataguru.cc/apis/](https://dataguru.cc/apis/)
- Use DataGuru from Claude, ChatGPT or Cursor through the MCP server: [https://dataguru.cc/mcp/](https://dataguru.cc/mcp/)
- Run thousands of inputs from a CSV at half price with batch jobs: [https://dataguru.cc/documentation/](https://dataguru.cc/documentation/)
- Other scraper APIs: [1688](https://github.com/dataguru-cc/1688-scraper-api), [Airbnb](https://github.com/dataguru-cc/airbnb-scraper-api), [Alibaba](https://github.com/dataguru-cc/alibaba-scraper-api), [AliExpress](https://github.com/dataguru-cc/aliexpress-scraper-api), [Amazon](https://github.com/dataguru-cc/amazon-scraper-api), [Apple App Store](https://github.com/dataguru-cc/apple-app-store-scraper-api), [arXiv](https://github.com/dataguru-cc/arxiv-scraper-api), [ASOS](https://github.com/dataguru-cc/asos-scraper-api), [Best Buy](https://github.com/dataguru-cc/best-buy-scraper-api), [Booking.com](https://github.com/dataguru-cc/booking-scraper-api), [Brave Search](https://github.com/dataguru-cc/brave-search-scraper-api), [CA State Bar](https://github.com/dataguru-cc/california-state-bar-scraper-api), [Capterra](https://github.com/dataguru-cc/capterra-scraper-api), [CoinGecko](https://github.com/dataguru-cc/coingecko-scraper-api), [CoinMarketCap](https://github.com/dataguru-cc/coinmarketcap-scraper-api), [Companies House](https://github.com/dataguru-cc/companies-house-scraper-api), [Costco](https://github.com/dataguru-cc/costco-scraper-api), [CourtListener](https://github.com/dataguru-cc/courtlistener-scraper-api), [Crunchbase](https://github.com/dataguru-cc/crunchbase-scraper-api), [Discord](https://github.com/dataguru-cc/discord-scraper-api), [DoorDash](https://github.com/dataguru-cc/doordash-scraper-api), [eBay](https://github.com/dataguru-cc/ebay-scraper-api), [Etsy](https://github.com/dataguru-cc/etsy-scraper-api), [Expedia](https://github.com/dataguru-cc/expedia-scraper-api), [Fiverr](https://github.com/dataguru-cc/fiverr-scraper-api), [FL Attorneys](https://github.com/dataguru-cc/florida-attorneys-scraper-api), [Flipkart](https://github.com/dataguru-cc/flipkart-scraper-api), [GitHub](https://github.com/dataguru-cc/github-scraper-api), [Glassdoor](https://github.com/dataguru-cc/glassdoor-scraper-api), [Google Flights](https://github.com/dataguru-cc/google-flights-scraper-api), [Google Patents](https://github.com/dataguru-cc/google-patents-scraper-api), [Google Play](https://github.com/dataguru-cc/google-play-scraper-api), [Google Scholar](https://github.com/dataguru-cc/google-scholar-scraper-api), [Google Search](https://github.com/dataguru-cc/google-search-scraper-api), [Grubhub](https://github.com/dataguru-cc/grubhub-scraper-api), [Home Depot](https://github.com/dataguru-cc/home-depot-scraper-api), [Hotels.com](https://github.com/dataguru-cc/hotels-com-scraper-api), [Instagram](https://github.com/dataguru-cc/instagram-scraper-api), [Investing.com](https://github.com/dataguru-cc/investing-com-scraper-api), [Justia](https://github.com/dataguru-cc/justia-scraper-api), [Kayak](https://github.com/dataguru-cc/kayak-scraper-api), [Kick](https://github.com/dataguru-cc/kick-scraper-api), [Lazada](https://github.com/dataguru-cc/lazada-scraper-api), [LinkedIn](https://github.com/dataguru-cc/linkedin-scraper-api), [MarketWatch](https://github.com/dataguru-cc/marketwatch-scraper-api), [Mercado Libre](https://github.com/dataguru-cc/mercado-libre-scraper-api), [Monster](https://github.com/dataguru-cc/monster-scraper-api), [NY Attorneys](https://github.com/dataguru-cc/new-york-attorneys-scraper-api), [OpenCorporates](https://github.com/dataguru-cc/opencorporates-scraper-api), [OpenTable](https://github.com/dataguru-cc/opentable-scraper-api), [PACER](https://github.com/dataguru-cc/pacer-scraper-api), [Pennsylvania Attorneys](https://github.com/dataguru-cc/pennsylvania-attorneys-scraper-api), [PitchBook](https://github.com/dataguru-cc/pitchbook-scraper-api), [Product Hunt](https://github.com/dataguru-cc/product-hunt-scraper-api), [Reddit](https://github.com/dataguru-cc/reddit-scraper-api), [Redfin](https://github.com/dataguru-cc/redfin-scraper-api), [Resy](https://github.com/dataguru-cc/resy-scraper-api), [Rightmove](https://github.com/dataguru-cc/rightmove-scraper-api), [SEC EDGAR](https://github.com/dataguru-cc/sec-edgar-scraper-api), [Seeking Alpha](https://github.com/dataguru-cc/seeking-alpha-scraper-api), [Shopee](https://github.com/dataguru-cc/shopee-scraper-api), [Skyscanner](https://github.com/dataguru-cc/skyscanner-scraper-api), [Stack Overflow](https://github.com/dataguru-cc/stack-overflow-scraper-api), [State Bar of Texas](https://github.com/dataguru-cc/state-bar-of-texas-scraper-api), [Target](https://github.com/dataguru-cc/target-scraper-api), [TikTok](https://github.com/dataguru-cc/tiktok-scraper-api), [TradingView](https://github.com/dataguru-cc/tradingview-scraper-api), [TripAdvisor](https://github.com/dataguru-cc/tripadvisor-scraper-api), [Trulia](https://github.com/dataguru-cc/trulia-scraper-api), [TrustRadius](https://github.com/dataguru-cc/trustradius-scraper-api), [Twitch](https://github.com/dataguru-cc/twitch-scraper-api), [Uber Eats](https://github.com/dataguru-cc/uber-eats-scraper-api), [Upwork](https://github.com/dataguru-cc/upwork-scraper-api), [Vrbo](https://github.com/dataguru-cc/vrbo-scraper-api), [Walmart](https://github.com/dataguru-cc/walmart-scraper-api), [Wayfair](https://github.com/dataguru-cc/wayfair-scraper-api), [X (Twitter)](https://github.com/dataguru-cc/twitter-scraper-api), [Yahoo Finance](https://github.com/dataguru-cc/yahoo-finance-scraper-api), [YouTube](https://github.com/dataguru-cc/youtube-scraper-api), [Zillow](https://github.com/dataguru-cc/zillow-scraper-api), [ZoomInfo](https://github.com/dataguru-cc/zoominfo-scraper-api), [Zoopla](https://github.com/dataguru-cc/zoopla-scraper-api)

## License

The example code is MIT licensed. Use of the DataGuru API is subject to the [terms of service](https://dataguru.cc/terms/).
