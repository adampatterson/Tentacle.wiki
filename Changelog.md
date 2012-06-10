## Beta

### Key bug fixes and changes
 + Module system added
  + functionality needs to be documented and embedded in the CMS on the admin side as well as making certain triggers/hooks available to the front end.
 + Subdirectory installation without configuration now supported
 + Can install on HTTP servers with ports other than 80
 + Consolidated configuration Deployment and Development modes.
 + Updated CodeMirror to v2.2
 + Replaced CKE with TinyMCE in favor of their external API
  + media manager in progress
 + Users can update their password
 + Snippets can be displayed in content using short codes. `[snippet slug=slug_name]` ( not hooked up to the front end )
 + Snippets can be displayed using `get_snippet( 'slug_name' );`
 + Edit posts
  + Update post type
  + Update categories
 + Install via curl get.tcms.me | sh
 + Unlimited page depth
  + Updated navigation tree to include the current page status
 + Schedule post date
 + body_class()
  + Improved
 + Tag content

## Updated docs
 * [[Reporting a bug]]
 * [[Changelog]]
 * [[Roadmap]]
 * [[Philosophy]]
 * [[Knowledge Base]]
  * [[Release Versioning]]
  * [[Browser Compatibility]]
  * [[Server Requirements]]
  * [[Contributing to Tentacle CMS]]
  * [[Coding Standards]]
  * [[Installation]]
  * [[Upgrading]]
  * [[Features]]
  * [[Scaffolding Structure]]
  * [[Template Structure]]
     * [[Standard Data]]
     * [[Page Meta]]
     * [[Scaffolded Data]]
     * [[Blog Loop]]
     * [[How content is parsed]]
  * [[Navigation]]
 * [[Credits]]
 * [[Hommage]]
 * [[License]]