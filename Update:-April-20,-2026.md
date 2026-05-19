<html>
<body>
<!--StartFragment--><html><head></head><body>
<hr>
<h1>BC Parks API Update — Strapi 5 Upgrade Guide</h1>
<p>We will be upgrading the BC Parks API platform from <strong>Strapi 4 → Strapi 5</strong>.</p>
<p>API consumers should test their existing integrations against the <strong>alpha-test environment</strong> prior to launch.</p>
<p>This upgrade introduces minor REST syntax changes, and <strong>GraphQL queries will require updates</strong>.</p>
<hr>
<h2>Strapi 5 (alpha-test)</h2>
<ul>
<li><strong>GraphQL:</strong> <a href="https://alpha-test-cms.bcparks.ca/graphql">https://alpha-test-cms.bcparks.ca/graphql</a></li>
<li><strong>REST example:</strong> <a href="https://alpha-test-cms.bcparks.ca/api/public-advisories">https://alpha-test-cms.bcparks.ca/api/public-advisories</a></li>
<li><strong>Documentation:</strong> <a href="https://alpha-test-cms.bcparks.ca/documentation">https://alpha-test-cms.bcparks.ca/documentation</a></li>
</ul>
<hr>
<h2>Summary of Expected Impact</h2>
<h3>REST APIs</h3>
<ul>
<li>Response structure remains largely similar</li>
<li>Existing numeric <strong>id</strong> values are still present</li>
<li>A new <strong>documentId</strong> field is now included</li>
<li>Some request parameters have been renamed (e.g., <code>select</code> → <code>fields</code>)</li>
<li>Filtering, sorting, pagination, and population syntax remain conceptually the same</li>
</ul>
<h3>GraphQL APIs</h3>
<ul>
<li>Query structure has changed</li>
<li>Fields are now <strong>flattened</strong> (no <code>data.attributes</code>)</li>
<li>Pagination uses <strong>nodes</strong> and <strong>pageInfo</strong></li>
<li><code>documentId</code> replaces numeric <code>id</code></li>
</ul>
<p>GraphQL users should review and test their queries.</p>
<hr>
<h2>REST Request Compatibility Guide</h2>
<p>Most REST integrations will continue to work with little or no change.<br>
Consumers should review field selection, publication filters, and pagination behavior.</p>
<h3>REST Comparison Table</h3>

Area | Strapi 4 | Strapi 5 | Action
-- | -- | -- | --
Field selection | select | fields | Update if used
Publication filter | publicationState | status | Update if used
Filtering syntax | filters[...] | filters[...] | No change expected
Sorting syntax | sort | sort | No change expected
Pagination syntax | pagination[...] | pagination[...] | No change expected
Populate relations | populate | populate | No change expected
Response IDs | id | id + documentId | No action required


<hr>
<h2>What We Recommend Testing</h2>
<h3>REST Consumers</h3>
<p>Test the following:</p>
<ul>
<li>Field selection (<code>select</code> vs <code>fields</code>)</li>
<li>Publication filters (<code>publicationState</code> vs <code>status</code>)</li>
<li>Pagination and sorting requests</li>
<li>Any use of <code>populate</code></li>
<li>Parsing of the new <code>documentId</code> field</li>
</ul>
<h3>GraphQL Consumers</h3>
<p>Test the following:</p>
<ul>
<li>Collection queries</li>
<li>Pagination behavior</li>
<li>Any query using <code>data.attributes</code></li>
<li>Any query using <code>id</code></li>
<li>Publication filters</li>
<li>Relation queries</li>
</ul>
<hr>

</body></html><!--EndFragment-->
</body>
</html>