# Shopify PHP API Wrapper - Function Reference
* [application-charge](#application-charge)
* [article](#article)
* [asset](#asset)
* [auth](#auth)
* [blog](#blog)
* [carrier-service](#carrier-service)
* [checkout](#checkout)
* [collect](#collect)
* [comment](#comment)
* [country](#country)
* [custom-collection](#custom-collection)
* [customer-address](#customer-address)
* [customer-group](#customer-group)
* [customer-saved-search](#customer-saved-search)
* [customer](#customer)
* [event](#event)
* [fulfillment-service](#fulfillment-service)
* [fulfillment](#fulfillment)
* [location](#location)
* [metafield](#metafield)
* [order-risk](#order-risk)
* [order](#order)
* [page](#page)
* [product-image](#product-image)
* [product-variant](#product-variant)
* [product](#product)
* [province](#province)
* [recurring-application-charge](#recurring-application-charge)
* [redirect](#redirect)
* [refund](#refund)
* [script-tag](#script-tag)
* [service-config](#service-config)
* [shop](#shop)
* [smart-collection](#smart-collection)
* [theme](#theme)
* [transaction](#transaction)
* [user](#user)
* [webhook](#webhook)

<br><br>

## application-charge
### [getApplicationCharges()](#getApplicationCharges)
All charges that have been requested are retrieved by this request.

* __since_id__ _(number)_  Restrict results to after the specified ID.
* __fields__ _(string)_  Comma-separated list of fields to include in the response.

<br>
### [getApplicationCharge()](#getApplicationCharge)
Retrive a single application charge.

* \*__id__ _(number)_  A unique numeric identifier for the application charge.
* __fields__ _(string)_  Comma-separated list of fields to include in the response.

<br>
### [createApplicationCharge()](#createApplicationCharge)
Create a new one-time application charge.

* __application_charge__
  * __name__ _(string)_  The name of the one-time application charge.
  * __price__ _(string)_  The price of the the one-time application charge.
  * __return_url__ _(string)_  The URL the customer is sent to once they accept/decline a charge.
  * __test__ _(boolean)_  States whether or not the application charge is a test transaction. Valid values are "true" or "null".

<br>
### [activeApplicationCharge()](#activeApplicationCharge)
Activate a previously accepted one-time application charge.

* \*__id__ _(number)_  A unique numeric identifier for the one-time application charge.
* __api_client_id__ _(number)_  
* __created_at__ _(string)_  The date and time when the one-time application charge was created. The API returns this value in ISO 8601 format.
* __price__ _(string)_  The price of the the one-time application charge.
* __return_url__ _(string)_  The URL the customer is sent to once they accept/decline a charge.
* __status__ _(string)_  The status of the application charge. Valid values are: pending: The application charge is pernding. accepted: The application charge has been accepted. declined: The application charge has been declined.
* __test__ _(string)_  States whether or not the application charge is a test transaction. Valid values are "true" or "null".
* __updated_at__ _(string)_  The date and time when the charge was last updated. The API returns this value in ISO 8601 format.
* __charge_type__ _(string)_  
* __decorated_return_url__ _(string)_  

<br>
### [getArticle()](#getArticle)
Get a single article by its ID and the ID of the parent blog.

* \*__blog_id__ _(number)_  The ID of the Blog.
* \*__article_id__ _(number)_  The ID of the Article.
* __fields__ _(string)_  comma-separated list of fields to include in the response.

<br>
### [createArticle()](#createArticle)
Create a new article for a blog

* \*__blog_id__ _(number)_  A unique numeric identifier for the blog containing the article.
* __article__
  * __author__ _(string)_  The name of the author of this article.
  * __title__ _(string)_  The title of the article.
  * __tags__ _(string)_  Tags are additional short descriptors formatted as a string of comma-separated values. For example, if an article has three tags: tag1, tag2, tag3.
  * __summary_html__ _(string)_  The text of the summary of the article, complete with HTML markup.
  * __body_html__ _(string)_  The text of the body of the article, complete with HTML markup.
  * __template_suffix__ _(string)_  States the name of the template an article is using if it is using an alternate template. If an article is using the default article.liquid template, the value returned is "null".
  * __published__ _(boolean)_  States whether or not the article is visible. Valid values are "true" for published or "false" for hidden.
  * __published_at__ _(string)_  The date and time when the article was published. The API returns this value in ISO 8601 format.
  * __user_id__ _(number)_  A unique numeric identifier for the author of the article.

<br>
<br><br>

## article
### [getArticles()](#getArticles)
Get a list of all articles from a certain blog.

* \*__blog_id__ _(number)_  The ID of the Blog.
* __limit__ _(number)_  Amount of results (default: 50)(maximum: 250).
* __page__ _(number)_  Page to show (default: 1).
* __since_id__ _(number)_  Restrict results to after the specified ID.
* __created_at_min__ _(string)_  Show articles created after date (format: 2008-12-31 03:00).
* __created_at_max__ _(string)_  Show articles created before date (format: 2008-12-31 03:00).
* __updated_at_min__ _(string)_  Show articles last updated after date (format: 2008-12-31 03:00).
* __updated_at_max__ _(string)_  Show articles last updated before date (format: 2008-12-31 03:00).
* __published_at_min__ _(string)_  Show articles published after date (format: 2008-12-31 03:00).
* __published_at_max__ _(string)_  Show articles published before date (format: 2008-12-31 03:00).
* __published_status__ _(string)_  published - Show only published articles. unpublished - Show only unpublished articles. any - Show all articles (default).
* __fields__ _(string)_  comma-separated list of fields to include in the response.

<br>
### [getArticlesCount()](#getArticlesCount)
Get a count of all articles from a certain blog.

* \*__blog_id__ _(number)_  The ID of the Blog.
* __created_at_min__ _(string)_  Count articles created after date (format: 2008-12-31 03:00).
* __created_at_max__ _(string)_  Count articles created before date (format: 2008-12-31 03:00).
* __updated_at_min__ _(string)_  Count articles last updated after date (format: 2008-12-31 03:00).
* __updated_at_max__ _(string)_  Count articles last updated before date (format: 2008-12-31 03:00).
* __published_at_min__ _(string)_  Count articles published after date (format: 2008-12-31 03:00).
* __published_at_max__ _(string)_  Count articles published before date (format: 2008-12-31 03:00).
* __published_status__ _(string)_  published - Count only published articles. unpublished - Count only unpublished articles. any - Count all articles (default).

<br>
### [getArticle()](#getArticle)
Get a single article by its ID and the ID of the parent blog.

* \*__blog_id__ _(number)_  The ID of the Blog.
* \*__article_id__ _(number)_  The ID of the Article.
* __fields__ _(string)_  comma-separated list of fields to include in the response.

<br>
### [createArticle()](#createArticle)
Create a new article for a blog

* \*__blog_id__ _(number)_  A unique numeric identifier for the blog containing the article.
* __article__
  * __author__ _(string)_  The name of the author of this article.
  * __title__ _(string)_  The title of the article.
  * __tags__ _(string)_  Tags are additional short descriptors formatted as a string of comma-separated values. For example, if an article has three tags: tag1, tag2, tag3.
  * __summary_html__ _(string)_  The text of the summary of the article, complete with HTML markup.
  * __body_html__ _(string)_  The text of the body of the article, complete with HTML markup.
  * __template_suffix__ _(string)_  States the name of the template an article is using if it is using an alternate template. If an article is using the default article.liquid template, the value returned is "null".
  * __published__ _(boolean)_  States whether or not the article is visible. Valid values are "true" for published or "false" for hidden.
  * __published_at__ _(string)_  The date and time when the article was published. The API returns this value in ISO 8601 format.
  * __user_id__ _(number)_  A unique numeric identifier for the author of the article.

<br>
### [updateArticle()](#updateArticle)
Create a new article for a blog.

* \*__blog_id__ _(number)_  A unique numeric identifier for the blog containing the article.
* \*__article_id__ _(number)_  A unique numeric identifier for the article you are updating.
* __article__
  * __id__ _(number)_  A unique numeric identifier for the article you are updating.
  * __author__ _(string)_  The name of the author of this article.
  * __title__ _(string)_  The title of the article.
  * __tags__ _(string)_  Tags are additional short descriptors formatted as a string of comma-separated values. For example, if an article has three tags: tag1, tag2, tag3.
  * __summary_html__ _(string)_  The text of the summary of the article, complete with HTML markup.
  * __body_html__ _(string)_  The text of the body of the article, complete with HTML markup.
  * __template_suffix__ _(string)_  States the name of the template an article is using if it is using an alternate template. If an article is using the default article.liquid template, the value returned is "null".
  * __published__ _(boolean)_  States whether or not the article is visible. Valid values are "true" for published or "false" for hidden.
  * __published_at__ _(string)_  The date and time when the article was published. The API returns this value in ISO 8601 format.
  * __user_id__ _(number)_  A unique numeric identifier for the author of the article.

<br>
### [getAuthors()](#getAuthors)
Get a list of all the authors of articles.

<br>
### [getTags()](#getTags)
Get a list of all the tags of articles.

* __popular__ _(boolean)_  A flag to indicate only to a certain number of the most popular tags.
* __limit__ _(number)_  The number of tags to return.

<br>
### [getBlogTags()](#getBlogTags)
Get a list of all tags from a specific blog.

* \*__blog_id__ _(number)_  Unique numeric identifier for the blog.
* __popular__ _(boolean)_  A flag to indicate only to a certain number of the most popular tags.
* __limit__ _(number)_  The number of tags to return.

<br>
### [deleteArticle()](#deleteArticle)
Delete an article of a blog.

* \*__blog_id__ _(number)_  Unique numeric identifier for the blog.
* \*__article_id__ _(number)_  Unique numeric identifier for the article.

<br>
<br><br>

## asset
### [getAssets()](#getAssets)
Listing theme assets only returns metadata about each asset. You need to request assets individually in order to get their contents.

* \*__id__ _(number)_  
* __fields__ _(string)_  Comma-separated list of fields to include in the response.

<br>
### [getAssetTemplate()](#getAssetTemplate)
Get an asset.

* \*__id__ _(number)_  The ID of the theme.
* __asset[key]__ _(string)_  

<br>
### [updateAsset()](#updateAsset)
PUT takes care of both creating new assets and updating existing ones.

* \*__id__ _(number)_  A unique numeric identifier for the asset.
* __asset__
  * __key__ _(string)_  The path to the asset within a shop. For example, the asset bg-body-green.gif is located in the assets folder.
  * __value__ _(string)_  The asset that you are adding.
  * __src__ _(string)_  Specifies the location of an asset.
  * __attachment__ _(string)_  An asset attached to a store's theme.
  * __source_key__ _(string)_  The source key copies an asset.

<br>
### [deleteAsset()](#deleteAsset)
Delete assets from your shop.

* \*__id__ _(number)_  The ID of the theme.
* __asset[key]__ _(number)_  

<br>
<br><br>

## auth
### [postAuth()](#postAuth)
Retrieve Access Token

* __client_id__ _(string)_  The API Key for the app.
* __client_secret__ _(string)_  The Shared Secret for the app.
* __code__ _(string)_  The authorization code provided in the redirect.

<br>
<br><br>

## blog
### [getBlogs()](#getBlogs)
Retrieve a list of all Blogs

* __since_id__ _(number)_  Restrict results to after the specified ID.
* __handle__ _(string)_  Filter by Blog handle.
* __fields__ _(string)_  Comma-separated list of fields to include in the response.

<br>
### [getBlogCount()](#getBlogCount)
Retrieve a count of all Blogs

<br>
### [getBlog()](#getBlog)
Retrieve a single Blog

* \*__id__ _(string)_  The ID of the Blog.
* __fields__ _(string)_  Comma-separated list of fields to include in the response.

<br>
### [createBlog()](#createBlog)
Create a new blog

* __blog__
  * __title__ _(string)_  The ID of the Blog.
  * __commentable__ _(string)_  Indicates whether readers can post comments to the blog and if comments are moderated or not. Possible values are: no (default): Readers cannot post comments to blog articles. moderate: Readers can post comments to blog articles, but comments must be moderated before they appear.
yes: Readers can post comments to blog articles without moderation.
  * __feedburner_location__ _(string)_  URL to the feedburner location for blogs that have enabled feedburner through their store admin.
  * __handle__ _(string)_  A human-friendly unique string for a blog automatically generated from its title. This handle is used by the Liquid templating language to refer to the blog.
  * __tags__ _(string)_  Tags are additional short descriptors formatted as a string of comma-separated values. For example, if an article has three tags: tag1, tag2, tag3.
  * __template_suffix__ _(string)_  States the name of the template a blog is using if it is using an alternate template. If a blog is using the default blog.liquid template, the value returned is "null".

<br>
### [updateBlog()](#updateBlog)
Update a blog

* \*__id__ _(number)_  The ID of the Blog.
* __blog__
  * __id__ _(number)_  The ID of the Blog.
  * __title__ _(string)_  The ID of the Blog.
  * __commentable__ _(string)_  Indicates whether readers can post comments to the blog and if comments are moderated or not. Possible values are: no (default): Readers cannot post comments to blog articles. moderate: Readers can post comments to blog articles, but comments must be moderated before they appear.
yes: Readers can post comments to blog articles without moderation.
  * __feedburner_location__ _(string)_  URL to the feedburner location for blogs that have enabled feedburner through their store admin.
  * __handle__ _(string)_  A human-friendly unique string for a blog automatically generated from its title. This handle is used by the Liquid templating language to refer to the blog.
  * __tags__ _(string)_  Tags are additional short descriptors formatted as a string of comma-separated values. For example, if an article has three tags: tag1, tag2, tag3.
  * __template_suffix__ _(string)_  States the name of the template a blog is using if it is using an alternate template. If a blog is using the default blog.liquid template, the value returned is "null".

<br>
### [deleteBlog()](#deleteBlog)
Delete a blog.

* \*__id__ _(number)_  Unique numeric identifier for the blog.

<br>
<br><br>

## carrier-service
### [getCarrierServices()](#getCarrierServices)
Retrieve a list of all Carrier Services

<br>
### [getCarrierService()](#getCarrierService)
Retrieve a single Carrier Service

* \*__id__ _(string)_  The ID of the Carrier Service.

<br>
### [createCarrierService()](#createCarrierService)
Create a Carrier Service.

* __carrier_service__
  * __name__ _(string)_  The name of the shipping service as seen by merchants and their customers.
  * __callback_url__ _(string)_  States the URL endpoint that shopify needs to retrieve shipping rates. This must be a public URL.
  * __format__ _(string)_  Default: json.
  * __service_discovery__ _(boolean)_  States if merchants are able to send dummy data to your service through the Shopify admin to see shipping rate examples. Valid values are true and false.
  * __carrier_service_type__ _(string)_  Distinguishes between api or legacy carrier services.
  * __active__ _(boolean)_  

<br>
### [updateCarrierService()](#updateCarrierService)
Update a Carrier Service.

* \*__id__ _(number)_  he ID number of the carrier service.
* __carrier_service__
  * __id__ _(number)_  The ID number of the carrier service.
  * __name__ _(string)_  The name of the shipping service as seen by merchants and their customers.
  * __callback_url__ _(string)_  States the URL endpoint that shopify needs to retrieve shipping rates. This must be a public URL.
  * __format__ _(string)_  Default: json.
  * __service_discovery__ _(boolean)_  States if merchants are able to send dummy data to your service through the Shopify admin to see shipping rate examples. Valid values are true and false.
  * __carrier_service_type__ _(string)_  Distinguishes between api or legacy carrier services.
  * __active__ _(boolean)_  

<br>
### [deleteCarrierService()](#deleteCarrierService)
Delete an carrier service.

* \*__id__ _(number)_  Unique numeric identifier for the carrier service.

<br>
<br><br>

## checkout
### [getCheckouts()](#getCheckouts)
Retrieve a list of all Checkouts

* __limit__ _(number)_  Amount of results (Default: 50) (Maximum: 250).
* __page__ _(number)_  Page to show (default: 1).
* __since_id__ _(number)_  Restrict results to after the specified ID.
* __created_at_min__ _(string)_  Show checkouts created after date (format: 2008-12-31 03:00).
* __created_at_max__ _(string)_  Show checkouts created before date (format: 2008-12-31 03:00).
* __updated_at_min__ _(string)_  Show checkouts last updated after date (format: 2008-12-31 03:00).
* __updated_at_max__ _(string)_  Show checkouts last updated before date (format: 2008-12-31 03:00).
* __status__ _(string)_  open - All open abandoned checkouts (default). closed - Show only closed abandoned checkouts.

<br>
### [getCheckoutCount()](#getCheckoutCount)
Retrieve a count of all Checkouts

<br>
<br><br>

## collect
### [getCollects()](#getCollects)
Retrieve a list of all Collects

* __page__ _(number)_  Page to show (default: 1).
* __limit__ _(number)_  Collects per page (default: 50) (maximum: 250).
* __fields__ _(string)_  Comma-separated list of fields to include in the response.
* __product_id__ _(number)_  List only collects for a certain product.
* __collection_id__ _(number)_  List only collects for a certain collection.

<br>
### [getCollectCount()](#getCollectCount)
Retrieve a count of all Collects

* __product_id__ _(number)_  List only collects for a certain product.
* __collection_id__ _(number)_  List only collects for a certain collection.

<br>
### [getCollect()](#getCollect)
Retrieve a single Collect

* \*__id__ _(string)_  The ID of the Collect.
* __fields__ _(string)_  Comma-separated list of fields to include in the response.

<br>
<br><br>

## comment
### [getComments()](#getComments)
Get a list of all comments.

* __limit__ _(number)_  Amount of results (default: 50)(maximum: 250).
* __page__ _(number)_  Page to show (default: 1).
* __since_id__ _(number)_  Restrict results to after the specified ID.
* __created_at_min__ _(string)_  Show comments created after date (format: 2008-12-31 03:00).
* __created_at_max__ _(string)_  Show comments created before date (format: 2008-12-31 03:00).
* __updated_at_min__ _(string)_  Show comments last updated after date (format: 2008-12-31 03:00).
* __updated_at_max__ _(string)_  Show comments last updated before date (format: 2008-12-31 03:00).
* __published_at_min__ _(string)_  Show comments published after date (format: 2008-12-31 03:00).
* __published_at_max__ _(string)_  Show comments published before date (format: 2008-12-31 03:00).
* __published_status__ _(string)_  published - Show only published comments. unpublished - Show only unpublished comments. any - Show all comments (default).
* __fields__ _(string)_  Comma-separated list of fields to include in the response.
* __status__ _(string)_  

<br>
### [getCommentCount()](#getCommentCount)
Get a count of all comments.

* __created_at_min__ _(string)_  Count comments created after date (format: 2008-12-31 03:00).
* __created_at_max__ _(string)_  Count comments created before date (format: 2008-12-31 03:00).
* __updated_at_min__ _(string)_  Count comments last updated after date (format: 2008-12-31 03:00).
* __updated_at_max__ _(string)_  Count comments last updated before date (format: 2008-12-31 03:00).
* __published_at_min__ _(string)_  Count comments published after date (format: 2008-12-31 03:00).
* __published_at_max__ _(string)_  Count comments published before date (format: 2008-12-31 03:00).
* __published_status__ _(string)_  published - Count only published comments. unpublished - Count only unpublished comments. any - Count all comments (default).
* __status__ _(string)_  

<br>
### [getComment()](#getComment)
Get a single comemnts by its ID.

* \*__id__ _(number)_  The ID of the comment.
* __fields__ _(string)_  Comma-separated list of fields to include in the response.

<br>
### [createComment()](#createComment)
Create a new comement for an article.

* __comment__
  * __body__ _(string)_  
  * __body_html__ _(string)_  
  * __author__ _(string)_  
  * __email__ _(string)_  
  * __ip__ _(number)_  
  * __blog_id__ _(number)_  
  * __article_id__ _(number)_  
  * __template_suffix__ _(string)_  
  * __published__ _(boolean)_  
  * __published_at__ _(string)_  
  * __user_id__ _(number)_  
  * __status__ _(string)_  
  * __user_agent__ _(string)_  

<br>
### [updateComment()](#updateComment)
Update a comement for an article.

* \*__id__ _(string)_  
* __comment__
  * __id__ _(string)_  
  * __body__ _(string)_  
  * __body_html__ _(string)_  
  * __author__ _(string)_  
  * __email__ _(string)_  
  * __ip__ _(number)_  
  * __blog_id__ _(number)_  
  * __article_id__ _(number)_  
  * __template_suffix__ _(string)_  
  * __published__ _(boolean)_  
  * __published_at__ _(string)_  
  * __user_id__ _(number)_  
  * __status__ _(string)_  
  * __user_agent__ _(string)_  

<br>
### [markCommentAsSpam()](#markCommentAsSpam)
Mark a comment as spam, helping to train our spam detection as well as remove the comment sometime soon.

* \*__id__ _(string)_  

<br>
### [markCommentAsNotSpam()](#markCommentAsNotSpam)
Mark a comment as not spam, restoring a comment marked as spam back to published.

* \*__id__ _(string)_  

<br>
### [markCommentAsApproved()](#markCommentAsApproved)
Approve a comment that is currently pending unapproved so that it will be published on the site.

* \*__id__ _(string)_  

<br>
### [removeComment()](#removeComment)
Remove a comment.

* __id__ _(string)_  

<br>
### [restoreComment()](#restoreComment)
Restore a comment.

* __id__ _(string)_  

<br>
<br><br>

## country
### [getCountries()](#getCountries)
Get a list of all countries.

* __since_id__ _(number)_  Restrict results to after the specified ID.
* __fields__ _(string)_  Comma-separated list of fields to include in the response.

<br>
### [getCountryCount()](#getCountryCount)
Get a count of all countries.

<br>
### [getCountry()](#getCountry)
Show country.

* \*__id__ _(string)_  The ID of the Country.
* __fields__ _(string)_  Comma-separated list of fields to include in the response.

<br>
### [createCountry()](#createCountry)
Create a country.

* __country__
  * __name__ _(string)_  The full name of the country, in English.
  * __code__ _(string)_  The ISO 3166-1 alpha-2 two-letter country code for the country. The code for a given country will be the same as the code for the same country in another shop.
  * __tax__ _(string)_  The national sales tax rate to be applied to orders made by customers from that country.

<br>
### [updateCountry()](#updateCountry)
Create a country.

* \*__id__ _(number)_  The unique numeric identifier for the country. It is important to note that the id for a given country in one shop will not be the same as the id for the same country in another shop.
* __country__
  * __id__ _(number)_  The unique numeric identifier for the country. It is important to note that the id for a given country in one shop will not be the same as the id for the same country in another shop.
  * __name__ _(string)_  The full name of the country, in English.
  * __code__ _(string)_  The ISO 3166-1 alpha-2 two-letter country code for the country. The code for a given country will be the same as the code for the same country in another shop.
  * __tax__ _(string)_  The national sales tax rate to be applied to orders made by customers from that country.

<br>
### [deleteCountry()](#deleteCountry)
Delete a country.

* \*__id__ _(number)_  Unique numeric identifier for the country.

<br>
<br><br>

## custom-collection
### [getCustomCollections()](#getCustomCollections)
Get a list of all custom collections that contain a given product

* __limit__ _(integer)_  Amount of results (default: 50) (maximum: 250)
* __page__ _(integer)_  Page to show (default: 1)
* __since_id__ _(integer)_  Restrict results to after the specified ID
* __title__ _(string)_  Filter by custom collection title
* __product_id__ _(integer)_  Filter by product id
* __handle__ _(string)_  Filter by custom collection handle
* __updated_at_min__ _(string)_  Show custom collections last updated after date (format: 2008-12-31 03:00)
* __updated_at_max__ _(string)_  Show custom collections last updated before date (format: 2008-12-31 03:00)
* __published_at_min__ _(string)_  Show custom collections published after date (format: 2008-12-31 03:00)
* __published_at_max__ _(string)_  Show custom collections published before date (format: 2008-12-31 03:00)
* __published_status__ _(string)_  published - Show only published custom collections. unpublished - Show only unpublished custom collections. any - Show all custom collections (default)
* __fields__ _(string)_  comma-separated list of fields to include in the response

<br>
### [getCustomCollectionCount()](#getCustomCollectionCount)
Retrieve a count of all Custom Collections

<br>
### [getCustomCollection()](#getCustomCollection)
Retrieve a single Blog

* \*__id__ _(number)_  The ID of the Custom Collection.

<br>
### [createCustomCollection()](#createCustomCollection)
Creates a custom collection.

* __custom_collection__
  * __body_html__ _(string)_  
  * __handle__ _(string)_  
  * __image__ _(string)_  
  * __metafield__ _(string)_  
  * __metafields__ _(string)_  
  * __published__ _(boolean)_  
  * __published_at__ _(string)_  
  * __published_scope__ _(string)_  
  * __sort_order__ _(string)_  
  * __template_suffix__ _(string)_  
  * __title__ _(boolean)_  
  * __collects__ _(string)_  

<br>
### [updateCustomCollection()](#updateCustomCollection)
Update a custom collection.

* \*__id__ _(number)_  
* __custom_collection__
  * __id__ _(number)_  
  * __body_html__ _(string)_  
  * __handle__ _(string)_  
  * __image__ _(string)_  
  * __metafield__ _(string)_  
  * __metafields__ _(string)_  
  * __published__ _(boolean)_  
  * __published_at__ _(string)_  
  * __published_scope__ _(string)_  
  * __sort_order__ _(string)_  
  * __template_suffix__ _(string)_  
  * __title__ _(boolean)_  
  * __collects__ _(string)_  

<br>
### [deleteCustomCollection()](#deleteCustomCollection)
Delete a custom collection.

* \*__id__ _(number)_  Unique numeric identifier for the custom collection.

<br>
<br><br>

## customer-address
### [getCustomerAddresses()](#getCustomerAddresses)
Retrieve all addresses for a customer

* \*__id__ _(integer)_  The ID of the Customer.
* __limit__ _(integer)_  Amount of results (default: 50) (maximum: 250)
* __page__ _(integer)_  Page to show (default: 1)

<br>
### [getCustomerAddress()](#getCustomerAddress)
Get a count of all articles from a certain blog

* \*__id__ _(integer)_  The ID of the Customer.
* \*__addressId__ _(integer)_  The ID of the Address.

<br>
### [createCustomerAddress()](#createCustomerAddress)
Creates a new address for a customer.

* __address__
  * __address1__ _(string)_  
  * __address2__ _(string)_  
  * __city__ _(string)_  
  * __company__ _(boolean)_  
  * __first_name__ _(string)_  
  * __last_name__ _(string)_  
  * __phone__ _(boolean)_  
  * __province__ _(string)_  
  * __country__ _(string)_  
  * __zip__ _(boolean)_  
  * __name__ _(boolean)_  
  * __province_code__ _(string)_  
  * __country_code__ _(string)_  
  * __country_name__ _(string)_  

<br>
### [updateCustomerAddress()](#updateCustomerAddress)
Update a a customers address.

* \*__customer_id__ _(number)_  
* \*__id__ _(number)_  
* __address__
  * __customer_id__ _(number)_  
  * __id__ _(number)_  
  * __address1__ _(string)_  
  * __address2__ _(string)_  
  * __city__ _(string)_  
  * __company__ _(boolean)_  
  * __first_name__ _(string)_  
  * __last_name__ _(string)_  
  * __phone__ _(boolean)_  
  * __province__ _(string)_  
  * __country__ _(string)_  
  * __zip__ _(boolean)_  
  * __name__ _(boolean)_  
  * __province_code__ _(string)_  
  * __country_code__ _(string)_  
  * __country_name__ _(string)_  

<br>
### [deleteCustomerAddress()](#deleteCustomerAddress)
Delete a customers address.

* \*__customer_id__ _(number)_  
* \*__id__ _(number)_  

<br>
### [deleteCustomerAddresses()](#deleteCustomerAddresses)
Ddestroying multiple customer addresses.

* \*__id__ _(number)_  
* __address_ids[]__ _(string)_  

<br>
### [setCustomersDefaultAddress()](#setCustomersDefaultAddress)
Assigning a new default address to a customer.

* \*__customer_id__ _(number)_  
* \*__id__ _(string)_  

<br>
<br><br>

## customer-group
### [getCustomerGroups()](#getCustomerGroups)
Get a list of all customer groups

<br>
### [getCustomerGroupCount()](#getCustomerGroupCount)
Get a count of all customer groups

<br>
### [getCustomerGroup()](#getCustomerGroup)
Retrieve a single Customer Group

* \*__id__ _(number)_  The ID of the Customer Group.

<br>
### [getCustomerGroupCustomers()](#getCustomerGroupCustomers)
Get all customers who match the criteria for the specified customer group

* \*__id__ _(number)_  The ID of the Customer Group.

<br>
<br><br>

## customer-saved-search
### [getCustomerSavedSearches()](#getCustomerSavedSearches)
Get a list of all customer saved searches

<br>
### [getCustomerSavedSearchesCount()](#getCustomerSavedSearchesCount)
Get a count of all customer saved searches

<br>
### [getCustomerSavedSearch()](#getCustomerSavedSearch)
Get a single customer saved search

* \*__id__ _(number)_  The ID of the Saved Search.

<br>
### [getCustomerSavedSearchCustomers()](#getCustomerSavedSearchCustomers)
Get all customers who match the criteria for the specified customer saved search

* \*__id__ _(number)_  The ID of the Saved Search.

<br>
### [createCustomerSavedSearch()](#createCustomerSavedSearch)
Create a new customer saved search.

* __customer_saved_search__
  * __name__ _(string)_  
  * __query__ _(string)_  
  * __body__ _(string)_  
  * __accepts_marketing__ _(boolean)_  
  * __country__ _(string)_  
  * __last_order_date__ _(string)_  
  * __orders_count__ _(string)_  
  * __state__ _(string)_  
  * __tag__ _(string)_  
  * __total_spent__ _(string)_  

<br>
### [updateCustomerSavedSearch()](#updateCustomerSavedSearch)
Update a customer saved search.

* \*__id__ _(number)_  
* __customer_saved_search__
  * __id__ _(number)_  
  * __name__ _(string)_  
  * __query__ _(string)_  
  * __body__ _(string)_  
  * __accepts_marketing__ _(boolean)_  
  * __country__ _(string)_  
  * __last_order_date__ _(string)_  
  * __orders_count__ _(string)_  
  * __state__ _(string)_  
  * __tag__ _(string)_  
  * __total_spent__ _(string)_  

<br>
### [deleteCustomerSavedSearch()](#deleteCustomerSavedSearch)
Delete a customers saved search.

* \*__id__ _(number)_  Unique numeric identifier for the CustomerSavedSearch.

<br>
<br><br>

## customer
### [getCustomers()](#getCustomers)
Retrieve all customers of a shop

<br>
### [getCustomerSearch()](#getCustomerSearch)
Retrieve a count of all Blogs

* __order__ _(string)_  Field and direction to order results by (default: last_order_date DESC)
* __query__ _(string)_  Text to search customers
* __page__ _(number)_  Page to show
* __limit__ _(number)_  Amount of results
* __fields__ _(string)_  comma-separated list of fields to include in the response

<br>
### [getCustomer()](#getCustomer)
Retrieve a single Customer

* __id__ _(string)_  The ID of the Customer.

<br>
### [createCustomer()](#createCustomer)
Create a new customer record.

* __customer__
  * __first_name__ _(string)_  The customer's first name.
  * __last_name__ _(string)_  The customer's last name.
  * __email__ _(string)_  The email address of the customer.
  * __verified_email__ _(boolean)_  States whether or not the email address has been verified.
  * __addresses__ _(string)_  A list of addresses for the customer.
  * __metafields__ _(string)_  
  * __send_email_invite__ _(boolean)_  
  * __password__ _(string)_  
  * __password_confirmation__ _(string)_  
  * __send_email_welcome__ _(boolean)_  
  * __accepts_marketing__ _(boolean)_  Indicates whether the customer has consented to be sent marketing material via email. Valid values are 'true' and 'false.'
  * __default_address__ _(string)_  The default address for the customer.
  * __multipass_identifier__ _(string)_  The customer's identifier used with Multipass login.
  * __last_order_id__ _(string)_  The id of the customer's last order.
  * __last_order_name__ _(string)_  The name of the customer's last order. This is directly related to the Order's name field.
  * __note__ _(string)_  A note about the customer.
  * __orders_count__ _(number)_  The number of orders associated with this customer.
  * __state__ _(string)_  The state of the customer in a shop.
  * __tags__ _(string)_  Tags are additional short descriptors formatted as a string of comma-separated values. For example, if an article has three tags: tag1, tag2, tag3.
  * __total_spent__ _(string)_  The total amount of money that the customer has spent at the shop.

<br>
### [updateCustomer()](#updateCustomer)
Update a customer record.

* \*__id__ _(number)_  The customers ID number.
* __customer__
  * __id__ _(number)_  The customer's ID number.
  * __first_name__ _(string)_  The customer's first name.
  * __last_name__ _(string)_  The customer's last name.
  * __email__ _(string)_  The email address of the customer.
  * __verified_email__ _(boolean)_  States whether or not the email address has been verified.
  * __addresses__ _(string)_  A list of addresses for the customer.
  * __metafields__ _(string)_  
  * __send_email_invite__ _(boolean)_  
  * __password__ _(string)_  
  * __password_confirmation__ _(string)_  
  * __send_email_welcome__ _(boolean)_  
  * __accepts_marketing__ _(boolean)_  Indicates whether the customer has consented to be sent marketing material via email. Valid values are 'true' and 'false.'
  * __default_address__ _(string)_  The default address for the customer.
  * __multipass_identifier__ _(string)_  The customer's identifier used with Multipass login.
  * __last_order_id__ _(string)_  The id of the customer's last order.
  * __last_order_name__ _(string)_  The name of the customer's last order. This is directly related to the Order's name field.
  * __note__ _(string)_  A note about the customer.
  * __orders_count__ _(number)_  The number of orders associated with this customer.
  * __state__ _(string)_  The state of the customer in a shop.
  * __tags__ _(string)_  Tags are additional short descriptors formatted as a string of comma-separated values. For example, if an article has three tags: tag1, tag2, tag3.
  * __total_spent__ _(string)_  The total amount of money that the customer has spent at the shop.

<br>
### [deleteCustomer()](#deleteCustomer)
Delete a customer.

* \*__id__ _(number)_  Unique numeric identifier for the customer.

<br>
<br><br>

## event
### [getEvents()](#getEvents)
Retrieve a list of all events.

* __limit__ _(number)_  Amount of results (default: 50) (maximum: 250).
* __page__ _(number)_  Page to show (default: 1).
* __since_id__ _(number)_  Restrict results to after the specified ID.
* __created_at_min__ _(string)_  Show articles created after date (format: 2008-12-31 03:00).
* __created_at_max__ _(string)_  Show articles created before date (format: 2008-12-31 03:00).
* __filter__ _(string)_  Only show events specified in filter.
* __verb__ _(string)_  Only show events of a certain kind.
* __fields__ _(string)_  Comma-separated list of fields to include in the response.

<br>
### [getEventCount()](#getEventCount)
Retrieve a count of all events.

* __created_at_min__ _(string)_  Show articles created after date (format: 2008-12-31 03:00).
* __created_at_max__ _(string)_  Show articles created before date (format: 2008-12-31 03:00).

<br>
### [getEvent()](#getEvent)
Retrieve a single event.

* \*__id__ _(string)_  The ID of the Event.
* __fields__ _(string)_  Comma-separated list of fields to include in the response.

<br>
<br><br>

## fulfillment-service
### [getFulfillmentServices()](#getFulfillmentServices)
Retrieve all fulfilment services.

* __scope__ _(string)_  

<br>
### [getFulfillmentService()](#getFulfillmentService)
Get a single fulfillment service.

* \*__id__ _(number)_  The ID number of the fulfillment service.

<br>
### [createFulfillmentService()](#createFulfillmentService)
Create a fulfilment for a specific order.

* __fulfillment_service__
  * __name__ _(string)_  
  * __callback_url__ _(string)_  
  * __inventory_management__ _(boolean)_  
  * __tracking_support__ _(boolean)_  
  * __requires_shipping_method__ _(boolean)_  
  * __format__ _(string)_  
  * __credential1__ _(string)_  
  * __credential2_exists__ _(string)_  
  * __handle__ _(string)_  
  * __provider_id__ _(string)_  

<br>
### [updateFulfillmentService()](#updateFulfillmentService)
Update a fulfillment service.

* \*__id__ _(number)_  The ID number of the fulfilment service.
* __fulfillment__
  * __id__ _(number)_  The ID number of the fulfillment service.
  * __name__ _(string)_  
  * __callback_url__ _(string)_  
  * __inventory_management__ _(boolean)_  
  * __tracking_support__ _(boolean)_  
  * __requires_shipping_method__ _(boolean)_  
  * __format__ _(string)_  
  * __credential1__ _(string)_  
  * __credential2_exists__ _(string)_  
  * __handle__ _(string)_  
  * __provider_id__ _(string)_  

<br>
### [deleteFulfillmentService()](#deleteFulfillmentService)
Delete a fulfillment service.

* \*__id__ _(number)_  Unique numeric identifier for the fulfillment service.

<br>
<br><br>

## fulfillment
### [getFulfillments()](#getFulfillments)
Retrieve all fulfilments for an order

* \*__order_id__ _(number)_  The ID of the order.
* __limit__ _(number)_  Amount of results (default: 50) (maximum: 250).
* __page__ _(number)_  Page to show (default: 1).
* __since_id__ _(number)_  Restrict results to after the specified ID.
* __created_at_min__ _(string)_  Show fulfillments created after date (format: 2008-12-31 03:00).
* __created_at_max__ _(string)_  Show fulfillments created before date (format: 2008-12-31 03:00).
* __updated_at_min__ _(string)_  Show fulfillments last updated after date (format: 2008-12-31 03:00).
* __updated_at_max__ _(string)_  Show fulfillments last updated before date (format: 2008-12-31 03:00).
* __fields__ _(number)_  Comma-separated list of fields to include in the response.

<br>
### [getFulfillmentCount()](#getFulfillmentCount)
Get a count of all fulfillments for a given order.

* \*__id__ _(number)_  The ID of the order.
* __created_at_min__ _(number)_  Count fulfillments created after date (format: 2008-12-31 03:00).
* __created_at_max__ _(number)_  Count fulfillments created before date (format: 2008-12-31 03:00).
* __updated_at_max__ _(number)_  Count fulfillments last updated before date (format: 2008-12-31 03:00).

<br>
### [getFulfillment()](#getFulfillment)
Get a single fulfillment for a given order.

* \*__order_id__ _(number)_  The ID number of the order.
* \*__id__ _(number)_  The ID number of the fulfillment.
* __fields__ _(number)_  Comma-separated list of fields to include in the response.

<br>
### [createFulfillment()](#createFulfillment)
Create a fulfilment for a specific order.

* \*__order_id__ _(number)_  The ID number of the order.
* __fulfillment__
  * __tracking_number__ _(string)_  Single shipping number.
  * __tracking_numbers__ _(string)_  A list of shipping numbers, provided by the shipping company.
  * __notify_customer__ _(boolean)_  The ISO 3166-1 alpha-2 two-letter country code for the country. The code for a given country will be the same as the code for the same country in another shop.
  * __line_items__ _(string)_  
  * __tracking_company__ _(string)_  The name of the shipping company.
  * __tracking_url__ _(string)_  The URL to track the fulfillment.
  * __tracking_urls__ _(string)_  The URLs to track the fulfillment.
  * __status__ _(string)_  The status of the fulfillment.
  * __receipt__ _(string)_  Text field that provides information about the receipt.

<br>
### [updateFulfillment()](#updateFulfillment)
Update a fulfilment.

* \*__order_id__ _(number)_  The ID number of the order.
* \*__id__ _(number)_  The ID number of the fulfilment.
* __fulfillment__
  * __order_id__ _(number)_  The ID number of the order.
  * __id__ _(number)_  The ID number of the fulfilment.
  * __tracking_number__ _(string)_  Single shipping number.
  * __tracking_numbers__ _(string)_  A list of shipping numbers, provided by the shipping company.
  * __notify_customer__ _(boolean)_  The ISO 3166-1 alpha-2 two-letter country code for the country. The code for a given country will be the same as the code for the same country in another shop.
  * __line_items__ _(string)_  
  * __tracking_company__ _(string)_  The name of the shipping company.
  * __tracking_url__ _(string)_  The URL to track the fulfillment.
  * __tracking_urls__ _(string)_  The URLs to track the fulfillment.
  * __status__ _(string)_  The status of the fulfillment.
  * __receipt__ _(string)_  Text field that provides information about the receipt.

<br>
### [completeFulfillment()](#completeFulfillment)
Complete a fulfillment.

* \*__order_id__ _(number)_  The ID number of the order.
* \*__id__ _(number)_  The ID number of the fulfilment.

<br>
### [cancelFulfillment()](#cancelFulfillment)
Complete a fulfillment.

* \*__order_id__ _(number)_  The ID number of the order.
* \*__id__ _(number)_  The ID number of the fulfilment.

<br>
<br><br>

## location
### [getLocations()](#getLocations)
Get a list of all locations for a shop.

<br>
### [getLocation()](#getLocation)
Get a single location by its ID.

* \*__id__ _(number)_  The ID of the location.

<br>
<br><br>

## metafield
### [getMetafields()](#getMetafields)
Get metafields that belong to a store

* __limit__ _(number)_  Amount of results (default: 50) (maximum: 250)
* __since_id__ _(number)_  Restrict results to after the specified ID
* __created_at_min__ _(string)_  Show metafields created after date (format: 2008-12-31 03:00)
* __created_at_max__ _(string)_  Show metafields created before date (format: 2008-12-31 03:00)
* __updated_at_min__ _(string)_  Show metafields last updated after date (format: 2008-12-31 03:00)
* __updated_at_max__ _(string)_  Show metafields last updated before date (format: 2008-12-31 03:00)
* __namepace__ _(string)_  Show metafields with given namespace
* __key__ _(string)_  Show metafields with given key
* __value_type__ _(string)_  string - Show only metafields with string value types. integer - Show only metafields with integer value types
* __fields__ _(string)_  Comma-separated list of fields to include in the response

<br>
### [getProductMetafields()](#getProductMetafields)
Get metafields that belong to a product

* \*__id__ _(string)_  The ID of the Product.

<br>
### [getMetafieldsCount()](#getMetafieldsCount)
Get a count of metafields that belong to a store

<br>
### [getProductMetafieldsCount()](#getProductMetafieldsCount)
Get a count of metafields that belong to a product

* \*__id__ _(number)_  The ID of the Product.

<br>
### [getMetafield()](#getMetafield)
Get a single store metafield by its ID

* \*__id__ _(number)_  The ID of the Metafield.

<br>
### [getProductMetafield()](#getProductMetafield)
Get a single product metafield by its ID

* \*__id__ _(number)_  The ID of the Product.
* \*__metafield_id__ _(number)_  The ID of the Metafield.

<br>
### [createMetafield()](#createMetafield)
Create a new metafield for a store

* __metafield__
  * __namespace__ _(string)_  The Namespace for the Metafield.
  * __key__ _(string)_  The Key for the Metafield.
  * __value__ _(string)_  The Value of the Metafield.
  * __value_type__ _(string)_  The Value Type of the Metafield.

<br>
### [createProductMetafield()](#createProductMetafield)
Create a new metafield for a product

* \*__id__ _(number)_  The ID of the Product.
* __metafield__
  * __namespace__ _(string)_  The Namespace for the Metafield.
  * __key__ _(string)_  The Key for the Metafield.
  * __value__ _(string)_  The Value of the Metafield.
  * __value_type__ _(string)_  The Value Type of the Metafield.

<br>
### [updateMetafield()](#updateMetafield)
Update a store Metafield

* \*__id__ _(number)_  The ID of the Product.
* __metafield__
  * __metafieldId__ _(integer)_  The ID for the Metafield.
  * __value__ _(string)_  The Value of the Metafield.
  * __value_type__ _(string)_  The Value Type of the Metafield.

<br>
### [updateProductMetafield()](#updateProductMetafield)
Update a Product Metafield

* \*__id__ _(number)_  The ID of the Product.
* \*__metafield_id__ _(number)_  The ID of the Metafield.
* __metafield__
  * __metafieldId__ _(number)_  The ID for the Metafield.
  * __value__ _(string)_  The Value of the Metafield.
  * __value_type__ _(string)_  The Value Type of the Metafield.

<br>
### [deleteMetafield()](#deleteMetafield)
Delete a store Metafield

* \*__id__ _(number)_  The ID of the Metafield.

<br>
### [deleteProductMetafield()](#deleteProductMetafield)
Delete a Product Metafield

* \*__id__ _(number)_  The ID of the Product.
* \*__metafieldId__ _(number)_  The ID of the Metafield.

<br>
<br><br>

## order-risk
### [getOrderRisks()](#getOrderRisks)
Get a list of all Order Risks.

* \*__id__ _(number)_  The unique ID number for the order.

<br>
### [getOrderRisk()](#getOrderRisk)
Get a count of all pages.

* \*__order_id__ _(number)_  The unique ID number for the order.
* \*__id__ _(number)_  The unique ID of the order risk.

<br>
### [updateOrderRisk()](#updateOrderRisk)
Update an Order Risk entry.

* \*__order_id__ _(number)_  The id of the order the order risk belongs to.
* \*__id__ _(number)_  A unique numeric identifier for the order risk.
* __risk__
  * __id__ _(number)_  A unique numeric identifier for the order risk.
  * __message__ _(string)_  A message that should be displayed to the merchant to indicate the results of the fraud check.
  * __recommendation__ _(string)_  The recommended action given to the merchant.
  * __source__ _(string)_  This indicates the source of the risk assessment.
  * __cause_cancel__ _(boolean)_  Use this flag when a fraud check is accompanied with a call to the Orders API to cancel the order. This will indicate to the merchant that this risk was severe enough to force cancellation of the order.
  * __score__ _(string)_  A number between 0 and 1 indicating percentage likelihood of being fraud.
  * __display__ _(boolean)_  States whether or not the risk is displayed. Valid values are "true" or "false".

<br>
### [deleteOrderRisk()](#deleteOrderRisk)
Delete an order risk entry. Consider updating a previous order risk with display set to false rather than deleting an entry.

* \*__id__ _(number)_  Unique numeric identifier for the order risk.
* \*__order_id__ _(number)_  Unique numeric identifier for the order.

<br>
<br><br>

## order
### [getOrders()](#getOrders)
Retrieve a list of Orders (OPEN Orders by default, use status=any for ALL orders).

* __limit__ _(number)_  Amount of results (default: 50) (maximum: 250).
* __page__ _(number)_  Page to show (default: 1).
* __since_id__ _(number)_  Restrict results to after the specified ID.
* __created_at_min__ _(string)_  Show orders created after date (format: 2008-12-31 03:00).
* __created_at_max__ _(string)_  Show orders created before date (format: 2008-12-31 03:00).
* __updated_at_min__ _(string)_  Show orders last updated after date (format: 2008-12-31 03:00).
* __updated_at_max__ _(string)_  Show orders last updated before date (format: 2008-12-31 03:00).
* __processed_at_min__ _(string)_  Show orders imported after date (format: 2008-12-31 03:00).
* __processed_at_max__ _(string)_  Show orders imported before date (format: 2008-12-31 03:00).
* __status__ _(string)_  
* __financial_status__ _(string)_  
* __fulfillment_status__ _(string)_  
* __fields__ _(string)_  Comma-separated list of fields to include in the response.

<br>
### [getOrder()](#getOrder)
Retrieve a specific order.

* __id__ _(string)_  The ID of the order.
* __fields__ _(string)_  Comma-separated list of fields to include in the response.

<br>
### [getOrderCount()](#getOrderCount)
Retrieve a count of all the orders.

* __created_at_min__ _(string)_  Count orders created after date (format: 2008-12-31 03:00).
* __created_at_max__ _(string)_  Count orders created before date (format: 2008-12-31 03:00).
* __updated_at_min__ _(string)_  Count orders last updated after date (format: 2008-12-31 03:00).
* __updated_at_max__ _(string)_  Count orders last updated before date (format: 2008-12-31 03:00).
* __status__ _(string)_  
* __financial_status__ _(string)_  
* __fulfillment_status__ _(string)_  

<br>
### [closeOrder()](#closeOrder)
Close an order.

* __id__ _(number)_  The ID of the order.

<br>
### [openOrder()](#openOrder)
Re-open a closed order.

* __id__ _(number)_  The ID of the order.

<br>
### [cancelOrder()](#cancelOrder)
Cancel an order.

* __id__ _(number)_  The ID of the order.
* __order__
  * __amount__ _(number)_  Amount to refund (decimal ex: 21.20). If set, Shopify will attempt to void/refund the payment depending on the status.
  * __restock__ _(boolean)_  Restock the items for this order back to your store.
  * __reason__ _(number)_  The reason for the order cancellation (one of customer, inventory, fraud, other).
  * __email__ _(boolean)_  Send an email to the customer notifying them of the cancellation.

<br>
### [createOrder()](#createOrder)
Create a new order.

* __order__
  * __email__ _(string)_  The customer's email address. Is required when a billing address is present.
  * __send_receipt__ _(boolean)_  The ID of the order.
  * __send_fulfillment_receipt__ _(boolean)_  
  * __line_items__ _(string)_  A list of line item objects, each one containing information about an item in the order.
  * __tax_lines__ _(string)_  An array of tax_line objects, each of which details the total taxes applicable to the order.
  * __transactions__ _(string)_  
  * __total_tax__ _(string)_  The sum of all the taxes applied to the order (must be positive).
  * __currency__ _(string)_  The three letter code (ISO 4217) for the currency used for the payment.
  * __customer__ _(string)_  
  * __financial_status__ _(string)_  
  * __billing_address__ _(string)_  The mailing address associated with the payment method.
  * __shipping_address__ _(string)_  The mailing address to where the order will be shipped.
  * __browser_ip__ _(string)_  The IP address of the browser used by the customer when placing the order.
  * __buyer_accepts_marketing__ _(boolean)_  Indicates whether or not the person who placed the order would like to receive email updates from the shop. This is set when checking the 'I want to receive occasional emails about new products, promotions and other news' checkbox during checkout. Valid values are true and false.
  * __cancel_reason__ _(string)_  The reason why the order was cancelled.
  * __cancelled_at__ _(string)_  The date and time when the order was cancelled. If the order was cancelled, the API returns this value in ISO 8601 format. If the order was not cancelled, this value is 'null.'
  * __cart_token__ _(string)_  Unique identifier for a particular cart that is attached to a particular order.
  * __client_details__ _(string)_  An object containing information about the client.
  * __closed_at__ _(string)_  The date and time when the order was closed. If the order was closed, the API returns this value in ISO 8601 format. If the order was not closed, this value is null.
  * __discount_codes__ _(string)_  Applicable discount codes that can be applied to the order. If no codes exist the value will default to blank.
  * __fulfillments__ _(string)_  
  * __fulfillment_status__ _(string)_  
  * __tags__ _(string)_  Tags are additional short descriptors, commonly used for filtering and searching, formatted as a string of comma-separated values. For example, if an order has three tags: tag1, tag2, tag3. Each individual tag is limited to 40 characters in length.
  * __landing_site__ _(string)_  The URL for the page where the buyer landed when entering the shop.
  * __name__ _(string)_  The customer's order name as represented by a number.
  * __note__ _(string)_  The text of an optional note that a shop owner can attach to the order.
  * __note_attributes__ _(string)_  Extra information that is added to the order. Each array entry must contain a hash with 'name' and 'value' keys as shown above.
  * __order_number__ _(string)_  A unique numeric identifier for the order. This one is used by the shop owner and customer. This is different from the id property, which is also a unique numeric identifier for the order, but used for API purposes.
  * __processed_at__ _(string)_  The date and time when the order was imported, in ISO 8601 format. This value can be set to dates in the past when importing from other systems. If no value is provided, it will be auto-generated.
  * __processing_method__ _(string)_  States the type of payment processing method. Valid values are: checkout, direct, manual, offsite or express.
  * __referring_site__ _(string)_  The website that the customer clicked on to come to the shop.
  * __refund__ _(string)_  The list of refunds applied to the order.
  * __shipping_lines__ _(string)_  An array of shipping_line objects, each of which details the shipping methods used.
  * __source_name__ _(string)_  Where the order originated.
  * __subtotal_price__ _(string)_  Price of the order before shipping and taxes.
  * __taxes_included__ _(boolean)_  States whether or not taxes are included in the order subtotal. Valid values are 'true' or 'false'.
  * __token__ _(string)_  Unique identifier for a particular order.
  * __total_discounts__ _(string)_  The total amount of the discounts to be applied to the price of the order.
  * __total_line_items_price__ _(string)_  The sum of all the prices of all the items in the order.
  * __total_price__ _(string)_  The sum of all the prices of all the items in the order, taxes and discounts included (must be positive).
  * __total_weight__ _(string)_  The sum of all the weights of the line items in the order, in grams.

<br>
### [updateOrder()](#updateOrder)
Create a new order.

* __id__ _(number)_  The ID of the order.
* __order__
  * __id__ _(number)_  The ID of the order.
  * __email__ _(string)_  The customer's email address. Is required when a billing address is present.
  * __send_receipt__ _(boolean)_  The ID of the order.
  * __send_fulfillment_receipt__ _(boolean)_  
  * __line_items__ _(string)_  A list of line item objects, each one containing information about an item in the order.
  * __tax_lines__ _(string)_  An array of tax_line objects, each of which details the total taxes applicable to the order.
  * __transactions__ _(string)_  
  * __total_tax__ _(string)_  The sum of all the taxes applied to the order (must be positive).
  * __currency__ _(string)_  The three letter code (ISO 4217) for the currency used for the payment.
  * __customer__ _(string)_  
  * __financial_status__ _(string)_  
  * __billing_address__ _(string)_  The mailing address associated with the payment method.
  * __shipping_address__ _(string)_  The mailing address to where the order will be shipped.
  * __browser_ip__ _(string)_  The IP address of the browser used by the customer when placing the order.
  * __buyer_accepts_marketing__ _(boolean)_  Indicates whether or not the person who placed the order would like to receive email updates from the shop. This is set when checking the 'I want to receive occasional emails about new products, promotions and other news' checkbox during checkout. Valid values are true and false.
  * __cancel_reason__ _(string)_  The reason why the order was cancelled.
  * __cancelled_at__ _(string)_  The date and time when the order was cancelled. If the order was cancelled, the API returns this value in ISO 8601 format. If the order was not cancelled, this value is 'null.'
  * __cart_token__ _(string)_  Unique identifier for a particular cart that is attached to a particular order.
  * __client_details__ _(string)_  An object containing information about the client.
  * __closed_at__ _(string)_  The date and time when the order was closed. If the order was closed, the API returns this value in ISO 8601 format. If the order was not closed, this value is null.
  * __discount_codes__ _(string)_  Applicable discount codes that can be applied to the order. If no codes exist the value will default to blank.
  * __fulfillments__ _(string)_  
  * __fulfillment_status__ _(string)_  
  * __tags__ _(string)_  Tags are additional short descriptors, commonly used for filtering and searching, formatted as a string of comma-separated values. For example, if an order has three tags: tag1, tag2, tag3. Each individual tag is limited to 40 characters in length.
  * __landing_site__ _(string)_  The URL for the page where the buyer landed when entering the shop.
  * __name__ _(string)_  The customer's order name as represented by a number.
  * __note__ _(string)_  The text of an optional note that a shop owner can attach to the order.
  * __note_attributes__ _(string)_  Extra information that is added to the order. Each array entry must contain a hash with 'name' and 'value' keys as shown above.
  * __order_number__ _(string)_  A unique numeric identifier for the order. This one is used by the shop owner and customer. This is different from the id property, which is also a unique numeric identifier for the order, but used for API purposes.
  * __processed_at__ _(string)_  The date and time when the order was imported, in ISO 8601 format. This value can be set to dates in the past when importing from other systems. If no value is provided, it will be auto-generated.
  * __processing_method__ _(string)_  States the type of payment processing method. Valid values are: checkout, direct, manual, offsite or express.
  * __referring_site__ _(string)_  The website that the customer clicked on to come to the shop.
  * __refund__ _(string)_  The list of refunds applied to the order.
  * __shipping_lines__ _(string)_  An array of shipping_line objects, each of which details the shipping methods used.
  * __source_name__ _(string)_  Where the order originated.
  * __subtotal_price__ _(string)_  Price of the order before shipping and taxes.
  * __taxes_included__ _(boolean)_  States whether or not taxes are included in the order subtotal. Valid values are 'true' or 'false'.
  * __token__ _(string)_  Unique identifier for a particular order.
  * __total_discounts__ _(string)_  The total amount of the discounts to be applied to the price of the order.
  * __total_line_items_price__ _(string)_  The sum of all the prices of all the items in the order.
  * __total_price__ _(string)_  The sum of all the prices of all the items in the order, taxes and discounts included (must be positive).
  * __total_weight__ _(string)_  The sum of all the weights of the line items in the order, in grams.

<br>
### [deleteOrder()](#deleteOrder)
Delete an order.

* __id__ _(number)_  Unique numeric identifier for the order.

<br>
<br><br>

## page
### [getPages()](#getPages)
Get a list of all pages.

* __limit__ _(number)_  Amount of results (default: 50)(maximum: 250).
* __page__ _(number)_  Page to show (default: 1).
* __since_id__ _(number)_  Restrict results to after the specified ID.
* __title__ _(string)_  Show pages by Title.
* __handle__ _(string)_  Filter by Page handle.
* __created_at_min__ _(string)_  Show pages created after date (format: 2008-12-31 03:00).
* __created_at_max__ _(string)_  Show pages created before date (format: 2008-12-31 03:00).
* __updated_at_min__ _(string)_  Show pages last updated after date (format: 2008-12-31 03:00).
* __updated_at_max__ _(string)_  Show pages last updated before date (format: 2008-12-31 03:00).
* __published_at_min__ _(string)_  Show pages published after date (format: 2008-12-31 03:00).
* __published_at_max__ _(string)_  Show pages published before date (format: 2008-12-31 03:00).
* __published_status__ _(string)_  published - Show only published pages. unpublished - Show only unpublished pages. any - Show all pages (default).
* __fields__ _(string)_  Comma-separated list of fields to include in the response.

<br>
### [getPageCount()](#getPageCount)
Get a count of all pages.

* __title__ _(string)_  Pages with a given title.
* __created_at_min__ _(string)_  Pages created after date (format: 2008-12-31 03:00).
* __created_at_max__ _(string)_  Pages created before date (format: 2008-12-31 03:00).
* __updated_at_min__ _(string)_  Pages last updated after date (format: 2008-12-31 03:00).
* __updated_at_max__ _(string)_  Pages last updated before date (format: 2008-12-31 03:00).
* __published_at_min__ _(string)_  Pages published after date (format: 2008-12-31 03:00).
* __published_at_max__ _(string)_  Pages published before date (format: 2008-12-31 03:00).
* __published_status__ _(string)_  published - Show only published pages. unpublished - Show only unpublished pages. any - Show all pages (default).

<br>
### [getPage()](#getPage)
Retrieve a single page.

* \*__id__ _(string)_  The ID of the Page.
* __fields__ _(string)_  Comma-separated list of fields to include in the response.

<br>
### [createPage()](#createPage)
Create a new page.

* __page__
  * __author__ _(string)_  The name of the person who created the page.
  * __body_html__ _(string)_  Text content of the page, complete with HTML markup.
  * __handle__ _(string)_  A human-friendly unique string for the page automatically generated from its title. This is used in shop themes by the Liquid templating language to refer to the page.
  * __published_at__ _(string)_  
  * __template_suffix__ _(string)_  The suffix of the liquid template being used. By default, the original template is called page.liquid, without any suffix. Any additional templates will be: page.suffix.liquid.
  * __title__ _(string)_  The title of the page.
  * __published__ _(boolean)_  

<br>
### [updatePage()](#updatePage)
Update a page.

* \*__id__ _(number)_  The ID of the page.
* __page__
  * __author__ _(string)_  The name of the person who created the page.
  * __body_html__ _(string)_  Text content of the page, complete with HTML markup.
  * __handle__ _(string)_  A human-friendly unique string for the page automatically generated from its title. This is used in shop themes by the Liquid templating language to refer to the page.
  * __published_at__ _(string)_  
  * __template_suffix__ _(string)_  The suffix of the liquid template being used. By default, the original template is called page.liquid, without any suffix. Any additional templates will be: page.suffix.liquid.
  * __title__ _(string)_  The title of the page.
  * __published__ _(boolean)_  

<br>
### [deletePage()](#deletePage)
Delete a page.

* \*__id__ _(number)_  Unique numeric identifier for the page.

<br>
<br><br>

## product-image
### [getProductImages()](#getProductImages)
Retrieve a list of all Product images.

* \*__id__ _(string)_  The ID of the Product.
* __since_id__ _(number)_  Restrict results to after the specified ID.
* __fields__ _(integer)_  Comma-separated list of fields to include in the response.

<br>
### [getProductImageCount()](#getProductImageCount)
Get a count of all product images

* \*__id__ _(number)_  The ID of the product.
* __since_id__ _(number)_  Restrict results to after the specified ID.
* __created_at_min__ _(string)_  Count articles created after date (format: 2008-12-31 03:00).
* __created_at_max__ _(string)_  Count articles created before date (format: 2008-12-31 03:00).
* __updated_at_min__ _(string)_  Count articles last updated after date (format: 2008-12-31 03:00).
* __updated_at_max__ _(string)_  Count articles last updated before date (format: 2008-12-31 03:00).
* __published_at_min__ _(string)_  Count articles published after date (format: 2008-12-31 03:00).
* __published_at_max__ _(string)_  Count articles published before date (format: 2008-12-31 03:00).

<br>
### [getProductImage()](#getProductImage)
Retrieve a single product image.

* \*__id__ _(number)_  The ID of the product image.

<br>
### [createProductImage()](#createProductImage)
Create a new product image.

* \*__id__ _(number)_  The ID of the product you wish to add the image to.
* __image__
  * __attachment__ _(string)_  
  * __filename__ _(string)_  
  * __src__ _(string)_  Specifies the location of the product image.
  * __position__ _(number)_  The order of the product image in the list. The first product image is at position 1 and is the main image for the product.
  * __variant_ids__ _(string)_  An array of variant ids associated with the image.
  * __metafields__ _(string)_  A categorization that a product can be tagged with, commonly used for filtering and searching.

<br>
### [updateProductImage()](#updateProductImage)
Update a product image.

* \*__product_id__ _(number)_  The ID of the product.
* \*__id__ _(number)_  The ID of the image.
* __image__
  * __product_id__ _(number)_  The ID of the product.
  * __id__ _(number)_  The ID of the image.
  * __attachment__ _(string)_  
  * __filename__ _(string)_  
  * __src__ _(string)_  Specifies the location of the product image.
  * __position__ _(number)_  The order of the product image in the list. The first product image is at position 1 and is the main image for the product.
  * __variant_ids__ _(string)_  An array of variant ids associated with the image.
  * __metafields__ _(string)_  A categorization that a product can be tagged with, commonly used for filtering and searching.

<br>
### [deleteProductImage()](#deleteProductImage)
Delete a product image.

* \*__id__ _(number)_  Unique numeric identifier for the image.
* \*__product_id__ _(number)_  Unique numeric identifier for the product.

<br>
<br><br>

## product-variant
### [getProductVariants()](#getProductVariants)
Retrieve a list of all product variants.

* \*__id__ _(number)_  ID of the product.
* __limit__ _(number)_  Amount of results.
* __page__ _(number)_  Page to show (Default: 1).
* __since_id__ _(number)_  Restrict results to after the specified ID,
* __fields__ _(string)_  Comma-separated list of fields to include in the response.

<br>
### [getProductVariantCount()](#getProductVariantCount)
Get a count of product variants.

* \*__id__ _(number)_  The ID of hte product.

<br>
### [getProductVariant()](#getProductVariant)
Get a single product variant by id.

* \*__id__ _(number)_  The ID of the product variant.
* __fields__ _(string)_  Comma-separated list of fields to include in the response.

<br>
### [createProductVariant()](#createProductVariant)
Create a new product variant.

* \*__id__ _(string)_  The ID of the product.
* __variant__
  * __barcode__ _(string)_  The barcode, UPC or ISBN number for the product.
  * __compare_at_price__ _(string)_  The competitors prices for the same item.
  * __fulfillment_service__ _(string)_  Service who is doing the fulfillment.
  * __grams__ _(number)_  The weight of the product variant in grams.
  * __inventory_management__ _(string)_  Specifies whether or not Shopify tracks the number of items in stock for this product variant.
  * __inventory_policy__ _(string)_  Specifies whether or not customers are allowed to place an order for a product variant when it's out of stock.
  * __inventory_quantity__ _(string)_  The number of items in stock for this product variant.
  * __old_inventory_quantity__ _(string)_  The original stock level the client believes the product variant has. This should be sent to avoid a race condition when the item being adjusted is simultaneously sold online.
  * __inventory_quantity_adjustment__ _(string)_  Instead of sending a new and old value for inventory an adjustment value can be sent. If an adjustment value is sent it will take priority.
  * __metafield__ _(string)_  Attaches additional information to a shop's resources.
  * __option__ _(string)_  Custom properties that a shop owner can use to define product variants. Multiple options can exist. Options are represented as: option1, option2, option3 etc.
  * __position__ _(string)_  The order of the product variant in the list of product variants. 1 is the first position.
  * __price__ _(string)_  The price of the product variant.
  * __product_id__ _(string)_  The unique numeric identifier for the product.
  * __requires_shipping__ _(string)_  Specifies whether or not a customer needs to provide a shipping address when placing an order for this product variant.
  * __sku__ _(string)_  A unique identifier for the product in the shop.
  * __taxable__ _(boolean)_  Specifies whether or not a tax is charged when the product variant is sole.
  * __title__ _(string)_  The title of the product variant.
  * __image_id__ _(string)_  The unique numeric identifier for one of the product's images.

<br>
### [updateProductVariant()](#updateProductVariant)
Update a product variant.

* \*__id__ _(string)_  The ID of the variant.
* __variant__
  * __id__ _(string)_  The ID of the variant.
  * __barcode__ _(string)_  The barcode, UPC or ISBN number for the product.
  * __compare_at_price__ _(string)_  The competitors prices for the same item.
  * __fulfillment_service__ _(string)_  Service who is doing the fulfillment.
  * __grams__ _(number)_  The weight of the product variant in grams.
  * __inventory_management__ _(string)_  Specifies whether or not Shopify tracks the number of items in stock for this product variant.
  * __inventory_policy__ _(string)_  Specifies whether or not customers are allowed to place an order for a product variant when it's out of stock.
  * __inventory_quantity__ _(string)_  The number of items in stock for this product variant.
  * __old_inventory_quantity__ _(string)_  The original stock level the client believes the product variant has. This should be sent to avoid a race condition when the item being adjusted is simultaneously sold online.
  * __inventory_quantity_adjustment__ _(string)_  Instead of sending a new and old value for inventory an adjustment value can be sent. If an adjustment value is sent it will take priority.
  * __metafield__ _(string)_  Attaches additional information to a shop's resources.
  * __option__ _(string)_  Custom properties that a shop owner can use to define product variants. Multiple options can exist. Options are represented as: option1, option2, option3 etc.
  * __position__ _(string)_  The order of the product variant in the list of product variants. 1 is the first position.
  * __price__ _(string)_  The price of the product variant.
  * __product_id__ _(string)_  The unique numeric identifier for the product.
  * __requires_shipping__ _(string)_  Specifies whether or not a customer needs to provide a shipping address when placing an order for this product variant.
  * __sku__ _(string)_  A unique identifier for the product in the shop.
  * __taxable__ _(boolean)_  Specifies whether or not a tax is charged when the product variant is sole.
  * __title__ _(string)_  The title of the product variant.
  * __image_id__ _(string)_  The unique numeric identifier for one of the product's images.

<br>
### [deleteProductVariant()](#deleteProductVariant)
Delete a product variant.

* \*__id__ _(number)_  Unique numeric identifier for the variant.
* \*__product_id__ _(number)_  Unique numeric identifier for the product.

<br>
<br><br>

## product
### [getProducts()](#getProducts)
Retrieve a list of all Products

* __limit__ _(integer)_  Amount of results (default: 50) (maximum: 250)
* __page__ _(integer)_  Page to show (default: 1)
* __since_id__ _(integer)_  Restrict results to after the specified ID
* __vendor__ _(string)_  Filter by product vendor
* __handle__ _(string)_  Filter by product handle
* __product_type__ _(string)_  Filter by product type
* __collection_id__ _(integer)_  Filter by collection id
* __created_at_min__ _(string)_  Show products created after date (format: 2008-12-31 03:00)
* __created_at_max__ _(string)_  Show products created before date (format: 2008-12-31 03:00)
* __updated_at_min__ _(string)_  Show products last updated after date (format: 2008-12-31 03:00)
* __updated_at_max__ _(string)_  Show products last updated before date (format: 2008-12-31 03:00)
* __published_at_min__ _(string)_  Show products published after date (format: 2008-12-31 03:00)
* __published_at_max__ _(string)_  Show products published before date (format: 2008-12-31 03:00)
* __published_status__ _(string)_  published - Show only published products. unpublished - Show only unpublished products. any - Show all products (default)
* __fields__ _(string)_  comma-separated list of fields to include in the response

<br>
### [getProductCount()](#getProductCount)
Retrieve a count of all Products

<br>
### [getProduct()](#getProduct)
Retrieve a single Product

* \*__id__ _(number)_  The ID of the Product.

<br>
### [createProduct()](#createProduct)
Create a new product.

* __product__
  * __body_html__ _(string)_  The description of the product, complete with HTML formatting.
  * __vendor__ _(string)_  The name of the vendor of the product.
  * __product_type__ _(string)_  A categorization that a product can be tagged with, commonly used for filtering and searching.
  * __handle__ _(string)_  A human-friendly unique string for the Product automatically generated from its title. They are used by the Liquid templating language to refer to objects.
  * __images__ _(string)_  A list of image objects, each one representing an image associated with the product.
  * __options__ _(string)_  Custom product property names like Size, Color, and Material. Products are based on permutations of these options. A product may have a maximum of 3 options. 255 characters limit each.
  * __published_at__ _(string)_  The date and time when the product was published. The API returns this value in ISO 8601 format.
  * __published_scope__ _(string)_  The sales channels in which the product is visible.
  * __tags__ _(string)_  A categorization that a product can be tagged with, commonly used for filtering and searching.
  * __template_suffix__ _(string)_  The suffix of the liquid template being used. By default, the original template is called product.liquid, without any suffix. Any additional templates will be: product.suffix.liquid.
  * __title__ _(string)_  The name of the product. In a shop's catalog, clicking on a product's title takes you to that product's page. On a product's page, the product's title typically appears in a large font.
  * __variants__ _(string)_  A list of variant objects, each one representing a slightly different version of the product. For example, if a product comes in different sizes and colors, each size and color permutation (such as small black, medium black, large blue), would be a variant.
  * __published__ _(boolean)_  The product status.

<br>
### [updateProduct()](#updateProduct)
Update an existing product.

* \*__id__ _(number)_  The products ID number.
* __product__
  * __id__ _(number)_  The products ID number.
  * __body_html__ _(string)_  The description of the product, complete with HTML formatting.
  * __vendor__ _(string)_  The name of the vendor of the product.
  * __product_type__ _(string)_  A categorization that a product can be tagged with, commonly used for filtering and searching.
  * __handle__ _(string)_  A human-friendly unique string for the Product automatically generated from its title. They are used by the Liquid templating language to refer to objects.
  * __images__ _(string)_  A list of image objects, each one representing an image associated with the product.
  * __options__ _(string)_  Custom product property names like Size, Color, and Material. Products are based on permutations of these options. A product may have a maximum of 3 options. 255 characters limit each.
  * __published_at__ _(string)_  The date and time when the product was published. The API returns this value in ISO 8601 format.
  * __published_scope__ _(string)_  The sales channels in which the product is visible.
  * __tags__ _(string)_  A categorization that a product can be tagged with, commonly used for filtering and searching.
  * __template_suffix__ _(string)_  The suffix of the liquid template being used. By default, the original template is called product.liquid, without any suffix. Any additional templates will be: product.suffix.liquid.
  * __title__ _(string)_  The name of the product. In a shop's catalog, clicking on a product's title takes you to that product's page. On a product's page, the product's title typically appears in a large font.
  * __variants__ _(string)_  A list of variant objects, each one representing a slightly different version of the product. For example, if a product comes in different sizes and colors, each size and color permutation (such as small black, medium black, large blue), would be a variant.
  * __published__ _(boolean)_  The product status.

<br>
### [deleteProduct()](#deleteProduct)
Delete a product from the shop.

* \*__id__ _(number)_  Unique numeric identifier for the product.

<br>
<br><br>

## province
### [getProvinces()](#getProvinces)
Get a all provinces.

* \*__country_id__ _(number)_  The id of the country the province belongs to.
* __since_id__ _(number)_  Restrict results to after the specified ID.
* __fields__ _(number)_  Comma-separated list of fields to include in the response.

<br>
### [getProvinceCount()](#getProvinceCount)
Get a count of all provinces.

* \*__country_id__ _(number)_  The id of the country the province belongs to.
* __since_id__ _(number)_  Restrict results to after the specified ID.

<br>
### [getProvince()](#getProvince)
Get a count of all provinces.

* \*__id__ _(number)_  The id of the province.
* \*__country_id__ _(number)_  The id of the country the province belongs to.
* __since_id__ _(number)_  Restrict results to after the specified ID.

<br>
### [updateProvince()](#updateProvince)
Update a province's tax rate.

* \*__id__ _(number)_  The id of the province.
* \*__country_id__ _(number)_  The id of the country the province belongs to.
* __province__
  * __tax__ _(string)_  New tax rate.

<br>
<br><br>

## recurring-application-charge
### [getRecurringApplicationCharges()](#getRecurringApplicationCharges)
All past and present recurring charge requests are retrieved by this request.

* __since_id__ _(number)_  
* __fields__ _(number)_  

<br>
### [getRecurringApplicationCharge()](#getRecurringApplicationCharge)
Get a recurring application charge.

* \*__id__ _(number)_  

<br>
### [createRecurringApplicationCharge()](#createRecurringApplicationCharge)
Create recurring application charge.

* __recurring_application_charge__
  * __name__ _(string)_  
  * __price__ _(string)_  
  * __return_url__ _(string)_  
  * __test__ _(boolean)_  
  * __trial_days__ _(number)_  
  * __activated_on__ _(string)_  
  * __billing_on__ _(string)_  
  * __cancelled_on__ _(string)_  
  * __trial_ends_on__ _(string)_  

<br>
### [activateRecurringApplicationCharge()](#activateRecurringApplicationCharge)
Activate recurring application charge.

* \*__id__ _(number)_  

<br>
### [deleteRecurringApplicationCharges()](#deleteRecurringApplicationCharges)
Cancel the current recurring charge for a shop.

* \*__id__ _(number)_  

<br>
<br><br>

## redirect
### [getRedirects()](#getRedirects)
Get a list of all URL redirects for your shop.

* __limit__ _(number)_  Amount of results (default: 50) (maximum: 250).
* __page__ _(number)_  Page to show (default: 1).
* __since_id__ _(number)_  Restrict results to after the specified ID.
* __path__ _(string)_  Show Redirects with given path.
* __target__ _(string)_  Show Redirects with given target.
* __fields__ _(string)_  Comma-separated list of fields to include in the response

<br>
### [getRedirectsCount()](#getRedirectsCount)
Get a count of all URL redirects for your shop.

* __path__ _(string)_  Count Redirects with given path.
* __target__ _(string)_  Count Redirects with given target.

<br>
### [getRedirect()](#getRedirect)
Get a single redirect.

* \*__id__ _(number)_  The ID of the Product.
* __fields__ _(string)_  Comma-separated list of fields to include in the response.

<br>
### [createRedirect()](#createRedirect)
Create a new redirect.

* __redirect__
  * __path__ _(string)_  The url path.
  * __target__ _(string)_  The target url.

<br>
### [updateRedirect()](#updateRedirect)
Update a redirect's path and/or target URIs.

* __id__ _(number)_  The ID of the redirect.
* __redirect__

<br>
### [deleteRedirect()](#deleteRedirect)
Delete a store redirect

* __id__ _(number)_  The ID of the redirect.

<br>
<br><br>

## refund
### [getRefund()](#getRefund)
Receive a singe refund.

* \*__id__ _(number)_  The ID of the refund.
* \*__order_id__ _(number)_  The ID of the order.
* __fields__ _(number)_  Comma-separated list of fields to include in the response.

<br>
<br><br>

## script-tag
### [getScriptTags()](#getScriptTags)
Receive a list of all script tags.

<br>
### [createScriptTag()](#createScriptTag)
Create a new script tag.

* __script_tag__
  * __event__ _(string)_  Should be onload
  * __src__ _(string)_  

<br>
### [updateScriptTag()](#updateScriptTag)
Update a script tag.

* \*__id__ _(number)_  The scripts ID number.
* __script_tag__
  * __id__ _(number)_  The scripts ID number.
  * __src__ _(string)_  

<br>
### [deleteScriptTag()](#deleteScriptTag)
Delete a script tag.

* \*__id__ _(number)_  The script tag ID number.

<br>
<br><br>

## service-config
<br><br>

## shop
### [getShop()](#getShop)
Retrieve Shop

* __fields__ _(string)_  Comma-separated list of fields to include in the response.

<br>
<br><br>

## smart-collection
### [getSmartCollections()](#getSmartCollections)
Receive a list of all SmartCollections.

* __limit__ _(number)_  Amount of results.
* __page__ _(number)_  Page to show.
* __since_id__ _(number)_  Restrict results to after the specified ID.
* __title__ _(number)_  Show smart collections with given title.
* __product_id__ _(number)_  Show smart collections that includes given product.
* __handle__ _(number)_  Filter by smart collection handle.
* __updated_at_min__ _(number)_  Show smart collections last updated after date (format: 2008-12-31 03:00).
* __updated_at_max__ _(number)_  Show smart collections last updated before date (format: 2008-12-31 03:00).
* __published_at_min__ _(number)_  Show smart collections published after date (format: 2008-12-31 03:00).
* __published_at_max__ _(number)_  Show smart collections published before date (format: 2008-12-31 03:00).
* __published_status__ _(number)_  
* __fields__ _(number)_  Ccomma-separated list of fields to include in the response.

<br>
### [getSmartCollectionsCount()](#getSmartCollectionsCount)
Get a count of all smart collections that contain a given product.

* __title__ _(string)_  Show smart collections with given title.
* __product_id__ _(number)_  Show smart collections that includes given product.
* __updated_at_min__ _(string)_  Show smart collections last updated after date (format: 2008-12-31 03:00).
* __updated_at_max__ _(string)_  Show smart collections last updated before date (format: 2008-12-31 03:00).
* __published_at_min__ _(string)_  Show smart collections published after date (format: 2008-12-31 03:00).
* __published_at_max__ _(string)_  Show smart collections published before date (format: 2008-12-31 03:00).
* __published_status__ _(string)_  

<br>
### [getSmartCollection()](#getSmartCollection)
Get a single smart collection.

* \*__id__ _(number)_  The ID of the smartcollection.
* __fields__ _(string)_  Comma-separated list of fields to include in the response.

<br>
### [createSmartCollection()](#createSmartCollection)
Create a new smart collection.

* __smart_collection__
  * __title__ _(number)_  Show smart collections with given title.
  * __image__ _(string)_  The collection image.
  * __body_html__ _(string)_  The description of the smart collection, complete with HTML markup. Many templates display this on their smart collection page.
  * __rules__ _(string)_  The list of rules that define what products go into the smart collection.
  * __published__ _(boolean)_  
  * __handle__ _(string)_  A human-friendly unique string for the smart collection automatically generated from its title. This is used in shop themes by the Liquid templating language to refer to the smart collection. Limit of 255 characters.
  * __published_at__ _(string)_  
  * __published_scope__ _(string)_  The sales channels in which the smart collection is visible.
  * __disjunctive__ _(boolean)_  If false, products must match all of the rules to be included in the collection. If true, products can only match one of the rules.
  * __sort_order__ _(string)_  The order in which products in the smart collection appear.
  * __template_suffix__ _(string)_  The suffix of the template you are using. By default, the original template is called product.liquid, without any suffix. Any additional templates will be: product.suffix.liquid.

<br>
### [updateSmartCollection()](#updateSmartCollection)
Update a smart collection.

* \*__id__ _(number)_  The ID of the smart collection.
* __smart_collection__
  * __id__ _(number)_  The ID of the smart collection.
  * __title__ _(number)_  Show smart collections with given title.
  * __image__ _(string)_  The collection image.
  * __body_html__ _(string)_  The description of the smart collection, complete with HTML markup. Many templates display this on their smart collection page.
  * __rules__ _(string)_  The list of rules that define what products go into the smart collection.
  * __published__ _(boolean)_  
  * __handle__ _(string)_  A human-friendly unique string for the smart collection automatically generated from its title. This is used in shop themes by the Liquid templating language to refer to the smart collection. Limit of 255 characters.
  * __published_at__ _(string)_  
  * __published_scope__ _(string)_  The sales channels in which the smart collection is visible.
  * __disjunctive__ _(boolean)_  If false, products must match all of the rules to be included in the collection. If true, products can only match one of the rules.
  * __sort_order__ _(string)_  The order in which products in the smart collection appear.
  * __template_suffix__ _(string)_  The suffix of the template you are using. By default, the original template is called product.liquid, without any suffix. Any additional templates will be: product.suffix.liquid.

<br>
### [updateSmartCollectionOrder()](#updateSmartCollectionOrder)
Update a smart collections sort order.

* \*__id__ _(number)_  The ID of the smart collection.
* __smart_collection__
  * __id__ _(number)_  The ID of the smart collection.
  * __products__ _(string)_  Array of product ids in the order you want them arranged. (Applies only when sort_order is set to manual)
  * __sort_order__ _(string)_  The type of sorting to apply. Valid values are listed in the Properties section above.

<br>
### [deleteSmartCollection()](#deleteSmartCollection)
Remove a smart collection.

* \*__id__ _(number)_  Unique numeric identifier for the smart collection.

<br>
<br><br>

## theme
### [getThemes()](#getThemes)
Receive a list of all themes.

* __role__ _(string)_  
* __fields__ _(string)_  Comma-separated list of fields to include in the response.

<br>
### [getTheme()](#getTheme)
Get a single theme.

* \*__id__ _(string)_  The ID of the theme.
* __fields__ _(string)_  Comma-separated list of fields to include in the response.

<br>
### [createTheme()](#createTheme)
Create a theme by providing the public URL of a .zip containing the theme. The theme always starts out with a role of unpublished. If a different role is provided in the POST request, the theme will be given that role only after all its files have been extracted and stored by Shopify (which might take a couple of minutes).

* __theme__
  * __name__ _(string)_  The name of the theme.
  * __src__ _(string)_  
  * __role__ _(string)_  Specifies how the theme is being used within the shop.

<br>
### [updateTheme()](#updateTheme)
Update an existing theme.

* \*__id__ _(number)_  The themes ID number.
* __product__
  * __id__ _(number)_  The themes ID number.
  * __name__ _(string)_  The description of the product, complete with HTML formatting.
  * __role__ _(string)_  A human-friendly unique string for the page automatically generated from its title. This is used in shop themes by the Liquid templating language to refer to the page.

<br>
### [deleteTheme()](#deleteTheme)
Remove a theme.

* \*__id__ _(number)_  Unique numeric identifier for the theme.

<br>
<br><br>

## transaction
### [getTransactions()](#getTransactions)
Get a list of all transactions for a given order.

* \*__order_id__ _(number)_  The order ID number.
* __since_id__ _(number)_  Restrict results to after the specified ID.
* __fields__ _(string)_  Comma-separated list of fields to include in the response.

<br>
### [getTransactionCount()](#getTransactionCount)
Count all a given order’s money transfers.

* \*__order_id__ _(number)_  The order ID number.

<br>
### [getTransaction()](#getTransaction)
Get a single webhook by id

* \*__order_id__ _(number)_  The ID of the Order.
* \*__id__ _(number)_  The ID of the Transaction.
* __fields__ _(string)_  A comma-separated list of the properties you want returned for each item in the result list. Use this parameter to restrict the returned list of items to showing only those properties you specify.


<br>
### [createTransaction()](#createTransaction)
Create a new transaction.

* \*__order_id__ _(number)_  The ID of the order.
* __transaction__
  * __amount__ _(number)_  The amount of money that the transaction was for.
  * __authorization__ _(string)_  The authorization code associated with the transaction.
  * __gateway__ _(string)_  The name of the gateway the transaction was issued through. A list of gateways can be found on Shopify's Payment Gateway page.
  * __payment_details__ _(string)_  An object containing information about the credit card used for this transaction.
  * __kind__ _(string)_  The kind of transaction.
  * __receipt__ _(string)_  
  * __error_code__ _(string)_  A standardized error code, independent of the payment provider. Value can be null.
  * __status__ _(string)_  The status of the transaction. Valid values are: pending, failure, success or error.
  * __test__ _(boolean)_  The option to use the transaction for testing purposes. Valid values are true or false.
  * __user_id__ _(number)_  The unique identifier for the user.
  * __currency__ _(number)_  The three letter code (ISO 4217) for the currency used for the payment.

<br>
### [updateWebhook()](#updateWebhook)
Update a new webhook.

* \*__id__ _(number)_  The ID of the webhook.
* __webhook__
  * __id__ _(number)_  The ID of the webhook.
  * __topic__ _(string)_  The event that will trigger the webhook. Valid values are: orders/create, orders/delete, orders/updated, orders/paid, orders/cancelled, orders/fulfilled, orders/partially_fulfilled, order_transactions/create, carts/create, carts/update, checkouts/create, checkouts/update, checkouts/delete, refunds/create, products/create, products/update, products/delete, collections/create, collections/update, collections/delete, customer_groups/create, customer_groups/update, customer_groups/delete, customers/create, customers/enable, customers/disable, customers/update, customers/delete, fulfillments/create, fulfillments/update, shop/update, disputes/create, disputes/update, app/uninstalled,
  * __address__ _(string)_  The URI where the webhook should send the POST request when the event occurs.
  * __format__ _(string)_  The format in which the webhook should send the data. Valid values are json and xml.
  * __metafield_namespaces__ _(string)_  (Optional) An array of namespaces for metafields that should be included in webhooks.

<br>
### [deleteRedirect()](#deleteRedirect)
Delete a webhook.

* \*__id__ _(number)_  The ID of the webhook.

<br>
<br><br>

## user
### [getUsers()](#getUsers)
Get a list of all users.

<br>
### [getUser()](#getUser)
Get a user.

* \*__id__ _(number)_  The ID of the user.

<br>
<br><br>

## webhook
### [getWebhooks()](#getWebhooks)
Get a list of all webhooks

* __address__ _(string)_  Use this parameter to retrieve only webhooks that possess the URI where the webhook sends the POST request when the event occurs.
* __created_at_max__ _(string)_  Use this parameter to retrieve only webhooks that were created <b>before</b> a given date and time (format: 2008-12-31 03:00).
* __created_at_min__ _(string)_  Use this parameter to retrieve only webhooks that were created <b>after</b> a given date and time (format: 2008-12-31 03:00).
* __fields__ _(string)_  A comma-separated list of the properties you want returned for each item in the result list. Use this parameter to restrict the returned list of items to showing only those properties you specify.
* __limit__ _(number)_  The maximum number of webhooks that should be returned. Setting this parameter outside the maximum range will result in an error.
* __page__ _(number)_  The page number of the result list to retrieve. Use this in tandem with limit to page through the webhooks in a shop.
* __since_id__ _(number)_  Use this parameter to restrict the returned list to only webhooks whose id is <b>greater</b> than the specified id.
* __topic__ _(string)_  Show webhooks with a given topic. Valid topics are: orders/create, orders/delete, orders/updated, orders/paid, orders/cancelled, orders/fulfilled, orders/partially_fulfilled, order_transactions/create, carts/create, carts/update, checkouts/create, checkouts/update, checkouts/delete, refunds/create, products/create, products/update, products/delete, collections/create, collections/update, collections/delete, customer_groups/create, customer_groups/update, customer_groups/delete, customers/create, customers/enable, customers/disable, customers/update, customers/delete, fulfillments/create, fulfillments/update, shop/update, disputes/create, disputes/update, app/uninstalled.
* __updated_at_min__ _(string)_  Use this parameter to retrieve only webhooks that were updated <b>before</b> a given date and time (format: 2008-12-31 03:00).
* __updated_at_max__ _(string)_  Use this parameter to retrieve only webhooks that were updated <b>after</b> a given date and time (format: 2008-12-31 03:00).

<br>
### [getWebhookCount()](#getWebhookCount)
Get a count of webhooks

* __address__ _(string)_  Use this parameter to retrieve only webhooks that possess the URI where the webhook sends the POST request when the event occurs.
* __topic__ _(string)_  Show webhooks with a given topic. Valid topics are: orders/create, orders/delete, orders/updated, orders/paid, orders/cancelled, orders/fulfilled, orders/partially_fulfilled, order_transactions/create, carts/create, carts/update, checkouts/create, checkouts/update, checkouts/delete, refunds/create, products/create, products/update, products/delete, collections/create, collections/update, collections/delete, customer_groups/create, customer_groups/update, customer_groups/delete, customers/create, customers/enable, customers/disable, customers/update, customers/delete, fulfillments/create, fulfillments/update, shop/update, disputes/create, disputes/update, app/uninstalled.

<br>
### [getWebhook()](#getWebhook)
Get a single webhook by id

* \*__id__ _(number)_  The ID of the Webhook.
* __fields__ _(string)_  A comma-separated list of the properties you want returned for each item in the result list. Use this parameter to restrict the returned list of items to showing only those properties you specify.


<br>
### [createWebhook()](#createWebhook)
Create a new webhook.

* __webhook__
  * __topic__ _(string)_  The event that will trigger the webhook. Valid values are: orders/create, orders/delete, orders/updated, orders/paid, orders/cancelled, orders/fulfilled, orders/partially_fulfilled, order_transactions/create, carts/create, carts/update, checkouts/create, checkouts/update, checkouts/delete, refunds/create, products/create, products/update, products/delete, collections/create, collections/update, collections/delete, customer_groups/create, customer_groups/update, customer_groups/delete, customers/create, customers/enable, customers/disable, customers/update, customers/delete, fulfillments/create, fulfillments/update, shop/update, disputes/create, disputes/update, app/uninstalled,
  * __address__ _(string)_  The URI where the webhook should send the POST request when the event occurs.
  * __format__ _(string)_  The format in which the webhook should send the data. Valid values are json and xml.
  * __metafield_namespaces__ _(string)_  (Optional) An array of namespaces for metafields that should be included in webhooks.

<br>
### [updateWebhook()](#updateWebhook)
Update a new webhook.

* \*__id__ _(number)_  The ID of the webhook.
* __webhook__
  * __id__ _(number)_  The ID of the webhook.
  * __topic__ _(string)_  The event that will trigger the webhook. Valid values are: orders/create, orders/delete, orders/updated, orders/paid, orders/cancelled, orders/fulfilled, orders/partially_fulfilled, order_transactions/create, carts/create, carts/update, checkouts/create, checkouts/update, checkouts/delete, refunds/create, products/create, products/update, products/delete, collections/create, collections/update, collections/delete, customer_groups/create, customer_groups/update, customer_groups/delete, customers/create, customers/enable, customers/disable, customers/update, customers/delete, fulfillments/create, fulfillments/update, shop/update, disputes/create, disputes/update, app/uninstalled,
  * __address__ _(string)_  The URI where the webhook should send the POST request when the event occurs.
  * __format__ _(string)_  The format in which the webhook should send the data. Valid values are json and xml.
  * __metafield_namespaces__ _(string)_  (Optional) An array of namespaces for metafields that should be included in webhooks.

<br>
### [deleteWebhook()](#deleteWebhook)
Delete a webhook.

* \*__id__ _(number)_  The ID of the webhook.

<br>
