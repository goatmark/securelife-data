# Testing Methodology

## Speed Tests
- Tool: speedtest-cli
- Frequency: 3x daily (8am, 2pm, 8pm UTC)
- Duration: 30 days minimum per VPN
- Locations: US-East, US-West, EU-West
- Format: CSV with timestamp, server, download, upload, latency, jitter

## Security Tests  
- DNS leak: dnsleaktest.com automated check
- WebRTC leak: browserleaks.com automated check
- Kill switch: Simulated network interruption
- Frequency: Daily

## Streaming Tests
- Services: Netflix US, BBC iPlayer, Hulu, Disney+
- Frequency: Weekly
- Method: Automated access check with region verification

*This methodology will be updated as testing infrastructure is built.*
