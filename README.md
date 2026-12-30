# monomyth-fse
Monomyth FSE is a minimal Full Site Editing (FSE) theme designed to work seamlessly with the Awesome No Code Platform. **Template parts (header, footer, sidebar) are rendered dynamically from Gutenberg blocks** that call Awesome Enterprise services.

### Changelog 

##### 1.0.6
* Removed: Page (No Title) template. Default pages already omit the title; use Page (With Title) when a title should appear.
* Fixed: Single articles render by setting current_post with method_exists
* Fixed: 404 page uses the core 404-layout module

##### 1.0.5
* Fixed: Let headings inherit their text color
* Fixed: Make page templates full-width-capable 

##### 1.0.4
* Improved: Added logo & screenshot
* Improved: Protects against common username enumeration techniques:
* Fixed: In case of SEO plugins, the title tag was getting duplicated.
  
##### 1.0.3
* Improved: Updated theme to support newer awesome css variables.
* Improved: Added support for adding custom scripts and styles using "header-script" and "footer-script" in both core as well as app config.

##### 1.0.2
* Fixed: Theme folder name on update was not getting created properly
* Fixed: Moved the helper methods into the theme integration class itself so it's self-contained.

##### 1.0.1
* Improved: Implemented github auto-update
* Fixed: Undefined $output Variable
* Fixed: Wrong Method Check Syntax
* Fixed: Style Dependency Issue

##### 1.0.0  
* Initial release

## We're Hiring!

<p align="center">
<a href="https://www.wpoets.com/careers/"><img src="https://www.wpoets.com/wp-content/uploads/2020/11/work-with-us_1776x312.png" alt="Join us at WPoets, We specialize in designing, building and maintaining complex enterprise websites and portals in WordPress."></a>
</p>
