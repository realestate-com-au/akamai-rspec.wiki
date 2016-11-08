One of the key features Akamai offers is caching - improving page load times by keeping a copy of frequently-visited pages instead of fetching them from your application.

Akamai-rspec provides several methods for ensuring that your application is cached correctly:

 * `expect('my url').to be_cacheable` will repeatedly fetch your URL and check Akamai debug headers to ensure it was cached
 * `expect('my url').to have_no_cache_set` ensures that your URL is not being cached. Good for content that changes on each page load (e.g. pages with A/B tests on them)
