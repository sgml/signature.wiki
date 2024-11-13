CQRS means that your read and write models become separate. Instead of interacting directly with the underlying datamodel, you will collect mutations on content using Event Sourcing (ES). This means that the events are collected very fast.

## Symfony/Rails/Laravel/Django/Flask

| **Apache HTTPD Module**¹ | **Ruby on Rails Equivalent**² | **Drupal Equivalent**³ | **Django Equivalent**⁴ | **Spring MVC Equivalent**⁵ |
|--------------------------|------------------------------|------------------------|-----------------------|----------------------------|
| **mod_rewrite**¹         | **rack-rewrite**²            | [**Redirect module**³](https://www.drupal.org/project/redirect) | **django-urls**⁴      | **spring-webmvc**⁵         |
| **mod_php**              | **Passenger**                | PHP is used for backend processing | **Django with WSGI**  | **Spring with Servlets**   |
| **mod_headers**          | **rack-headers**             | [**Drupal Header module**](https://www.drupal.org/project/header) | **django-headers**    | **spring-webmvc**          |
| **mod_security**         | **rack-security**            | Drupal uses .htaccess for security | **django-security**   | **spring-security**        |
| **mod_proxy**            | **rack-proxy**               | N/A                   | **django-proxy**      | **spring-proxy**           |
| **mod_filter**           | **rack-filter**              | [**Drupal Filter module**](https://www.drupal.org/project/form_filter_fields) | **django-filter**     | **spring-filter**          |
| **mod_cache**            | **rack-cache**               | [**Drupal Cache API**](https://www.drupal.org/docs/8/api/cache-api/cache-api-overview) | **django-cache**      | **spring-cache**           |
| **mod_dav**              | **N/A**                      | [**Drupal WebDAV module**](https://www.drupal.org/project/webdav) | **django-dav**        | **N/A**                    |
| **mod_env**              | **rack-env**                 | [**Drupal Environment Indicator**](https://www.drupal.org/project/environment_indicator) | **django-environ**    | **spring-env**             |
| **mod_file_cache**       | **N/A**                      | [**Drupal Cache API**](https://www.drupal.org/docs/8/api/cache-api/cache-api-overview) | **django-file-cache** | **N/A**                    |
| **mod_info**             | **N/A**                      | N/A                   | **django-info**       | **spring-info**            |
| **mod_heartbeat**        | **N/A**                      | N/A                   | **django-heartbeat**  | **spring-heartbeat**       |
| **mod_so**               | **N/A**                      | N/A                   | **django-so**         | **spring-so**              |
| **mod_status**           | **N/A**                      | N/A                   | **django-status**     | **spring-status**          |
| **mod_wsgi**             | **Phusion Passenger**        | N/A                   | **django-wsgi**       | **spring-wsgi**            |


### References
* https://rubygarage.org/blog/ruby-on-rails-and-symfony-comparison
* https://steelkiwi.com/blog/ruby-django-laravel-frameworks-comparison/
* https://blog.arkency.com/2017/05/whats-inside-the-rails-ddd-workshop-application/
* https://blog.arkency.com/2015/07/testing-event-sourced-application/
* https://www.thedigitalcatonline.com/blog/2016/11/14/clean-architectures-in-python-a-step-by-step-example/

## CQRS
* http://www.bizcoder.com/for-xml-path-and-cqrs
* https://phil.tech/2018/05/21/picking-an-api-paradigm-implementation/
* https://docs.microsoft.com/en-us/azure/architecture/patterns/cqrs

## gRPC
* https://docs.microsoft.com/en-us/archive/msdn-magazine/authors/dino_esposito

## XMPP
* https://planet.jabber.org/
* http://blog.fanout.io/2013/10/09/publishing-json-over-xmpp/

## ESB
* https://blogs.mulesoft.com/tag/esb/

## XQuery
* https://dzone.com/articles/five-tips-for-simplifying-semantic-namespaces

## GraphQL
* https://no-kill-switch.ghost.io/graphql-is-awesome-you-should-probably-not-use-it/