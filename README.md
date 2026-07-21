# esg-performance-dashboardGlobal ESG Performance Dashboard

An interactive Power BI dashboard exploring global sustainability performance using the World Bank's Sovereign ESG Data Portal — covering 214 countries across Environment, Social, and Governance indicators.

I built this to connect my background in Corporate Responsibility at Deloitte India with the analytics skills I'm now developing in my Master's. Rather than just charting numbers, I built a proper data model — a Pillar/Group dimension table mapping every indicator to its ESG category — so the dashboard supports real drill-down: by country, region, income group, and year, not just a static view.

The current view focuses on total CO2 emissions, showing how emissions scale with economic size (China, the US, and India lead, reflecting overall output rather than efficiency per person).

While building this, I ran into a real data issue: summary values were returning blank for certain filter combinations. I traced it to a mismatch between the selected year range and the years each indicator actually reports — not every country reports every indicator every year. I resolved it by making the logic dynamically find the latest available year per indicator, then verified the fix held across multiple indicators before finalizing.

Tools: Power BI · Power Query · DAX
Source: World Bank Sovereign ESG Data Portal | https://esgdata.worldbank.org/data/download?lang=en
