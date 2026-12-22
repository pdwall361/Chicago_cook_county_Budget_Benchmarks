# Chicago & Cook County — School and Municipal Budget Benchmarks

Independent public-data dashboard. No API keys, runtime backend, dependencies or build step required.

## Deploy to Vercel

1. Extract this ZIP. Create a new public repository under your personal GitHub account.
2. Upload all eight extracted files to the repository root (not the ZIP or an enclosing folder).
3. In Vercel, Add New Project and import the repository. Use framework preset Other and the repository root as the root directory. The supplied vercel.json specifies a static deployment.
4. Deploy. Open the URL and verify the school home page and /city.html. Select Compare Cities or Finance General on the city dashboard.

The root page contains the Cook County schools dashboard; city.html contains Chicago municipal spending and peer comparisons. The two pages link to one another.

## Data and limitations
- School dashboard: district enrollment and finance histories, FY2024–25 spending, SY2026 results, ACS household income and TY2023 district tax rates. See Sources & Methodology in the app.
- City dashboard: 57,028 adopted appropriation lines (2011–2026), 2026 revenue data, gross versus net budget distinctions, separate public agency budgets, Finance General history and underlying spending accounts.
- Peer comparison: Lincoln Institute Fiscally Standardized Cities database, 2023 release; 218 city labels, 1977–2023, 21 measures, real per-resident spending. Municipal-only or standardized local-government comparisons.
- Budgeted amounts are not actual audited expenditures. Finance General historical groupings are reconstructed using account codes. Comparable peer-city data ends in 2023. National inflation adjustments do not account for regional cost of living.

All data files are included locally. Source links and methods are available in the dashboards. This is not an official government publication.
