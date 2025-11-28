17.1 Overview

TGTRACING builds three domain-specific engines on top of the Origin-Core architecture:

Phone Anchor Engine — deterministic phone-to-location inference

Track Link Engine — consent-based behavioral/environmental analysis

Env-Shield Engine — network & VPN environment detection

All three engines follow the Core principles:

Universe isolation

explicit routing

SC-based computation

minimal side effects

strict data schema

deterministic outputs

17.2 Phone Anchor Engine
17.2.1 Purpose

The Phone Anchor Engine provides deterministic, privacy-first location intelligence derived from:

country code

national destination code (NDC)

geolocation databases

city pools

anchor fallback rules

It does not guess precise locations but infers the most probable city-level anchor.

17.2.2 Processing Pipeline
normalize phone → detect country → match NDC → city candidate search →
fallback rules → confidence scoring → anchor output

17.2.3 Key Features

deterministic NDC matching

194-country support

multi-source city pools

configurable fallback logic

traceable inference (source: gps/ip/ndc/pool)

17.2.4 Output Structure
{
  "cc": "61",
  "city": "Melbourne",
  "lat": -37.8136,
  "lng": 144.9631,
  "confidence": 0.91,
  "source": "ndc"
}

17.3 Track Link Engine
17.3.1 Purpose

The Track Link Engine generates secure, consent-based tracking links and evaluates visitor behavior and environment:

link lifecycle

viewer session

location fingerprinting

risk scoring

replay/loop detection

17.3.2 Processing Flow
create link → distribute → visitor open → environment scan →
location extraction → anomaly detection → risk evaluation

17.3.3 Risk Model Inputs

GPS vs IP mismatch

device fingerprint

network class

VPN indicators

refresh frequency

movement pattern

17.3.4 Output Example
{
  "coords": [13.746, 100.532],
  "vpn": false,
  "device": "mobile",
  "risk_score": 72,
  "risk_level": "medium"
}

17.4 Env-Shield Engine
17.4.1 Purpose

The Env-Shield Engine analyzes request environments to detect:

VPN usage

datacenter IPs

carrier vs non-carrier networks

ASN anomalies

IP reputation risks

17.4.2 Detection Chain
IP classification → ASN lookup → VPN flag →
network-type inference → reputation model → risk reasoning

17.4.3 Output Example
{
  "vpn": true,
  "network_type": "datacenter",
  "asn": 20473,
  "risk_score": 94,
  "risk_level": "high",
  "reasons": [
    "VPN detected",
    "Datacenter network"
  ]
}


