## CI/CD
```
                          ┌──────────────────────────┐
                          │        GitHub Repo       │
                          │    (Phoenix / Elixir)    │
                          └─────────────┬────────────┘
                                        │
                                        ▼
                          ┌──────────────────────────┐
                          │   GitHub Actions Trigger │
                          │  (push / PR to main)     │
                          └─────────────┬────────────┘
                                        │
                                        ▼
                          ┌──────────────────────────┐
                          │     Checkout Code        │
                          │  actions/checkout@v4     │
                          └─────────────┬────────────┘
                                        │
                                        ▼
                          ┌──────────────────────────┐
                          │ Install Erlang + Elixir  │
                          │   erlef/setup-beam@v1    │
                          └─────────────┬────────────┘
                                        │
                                        ▼
                          ┌──────────────────────────┐
                          │       Cache deps         │
                          │     actions/cache@v4     │
                          └─────────────┬────────────┘
                                        │
                                        ▼
                          ┌──────────────────────────┐
                          │      mix deps.get        │
                          └─────────────┬────────────┘
                                        │
                                        ▼
                          ┌──────────────────────────┐
                          │      mix compile         │
                          │   (CI = compiler)        │
                          └─────────────┬────────────┘
                                        │
                                        ▼
                          ┌──────────────────────────┐
                          │        mix test          │
                          └─────────────┬────────────┘
                                        │
                                        ▼
                          ┌──────────────────────────┐
                          │   (optional) Node setup  │
                          │   assets build + digest  │
                          └─────────────┬────────────┘
                                        │
                                        ▼
                          ┌──────────────────────────┐
                          │ (optional) mix release   │
                          │   Build Phoenix Release  │
                          └─────────────┬────────────┘
                                        │
                                        ▼
                          ┌──────────────────────────┐
                          │   CI Artifact Upload     │
                          │ (release tarball, etc.)  │
                          └──────────────────────────┘

```

## Publishing

| Platform | Notes | Publishing Complexity |
|----------|-------|-----------------------|
| Dev.to   | Community blogging platform — publish Elixir tutorials, articles, and projects | Low — simple signup, Markdown posts, instant publishing |
| LinkedIn | Professional network — list Elixir as a skill, get endorsements, publish posts | Medium — requires professional profile setup, endorsements depend on network |
| Hex.pm   | Official Elixir package registry — strongest proof of expertise via published libraries | High — requires working Elixir package, semantic versioning, documentation, and community standards |

## Concepts
* https://hexdocs.pm/elixir/main/patterns-and-guards.html
* https://elixirschool.com/en/lessons/basics/pattern_matching
* https://whatdidilearn.info/2017/09/27/a-quick-glance-on-basic-types-in-elixir.html
* https://serokell.io/blog/introduction-to-elixir
* https://inquisitivedeveloper.com/lwm-elixir-2/
* https://platform.sh/blog/2020/elixir/
* https://dockyard.com/blog/2018/07/18/all-for-reliability-reflections-on-the-erlang-thesis
* https://www.erlang-solutions.com/blog/remembering-joe-a-quarter-of-a-century-of-inspiration-and-friendship.html
* https://news.ycombinator.com/item?id=19706514

## Use Cases
* https://elixirmerge.com/p/how-glific-utilized-elixir-for-social-sector-communication
* https://elixir-lang.org/blog/2020/10/27/delivering-social-change-with-elixir-at-change.org/
* https://best-of-web.builder.io/library/elixir-lang/elixir
* https://underjord.io/overview-elixir.html
* https://www.codementor.io/@mail84/why-the-elixir-language-has-great-potential-8uexemahz
* https://www.squash.io/implementing-enterprise-functionalities-in-phoenix-apps-using-elixir/
* https://bytegoblin.io/blog/the-benefits-of-using-elixir-for-backend-development-our-perspective.mdx

## Jobs
* https://elixirforum.com/c/community/elixir-jobs/16
* https://www.monterail.com/blog/famous-companies-using-elixir
* https://docs.moodle.org/dev/index.php?title=MoodleNet/tech/stack&oldid=54610
* https://www.freshcodeit.com/blog/leading-companies-using-elixir-7-use-cases
* https://serokell.io/blog/elixir-companies

## Comparison
* https://www.nickaws.net/elixir/2019/04/29/Goodbye-Joe.html
* https://www.codeconvert.ai/elixir-to-haskell-converter

## CSRF
* https://hexdocs.pm/plug/Plug.CSRFProtection.html
* https://angelika.me/2019/12/31/csrf-protection-in-phoenix/

## Cheatsheet
* https://elixir-lang.org/cheatsheets/
* https://devhints.io/elixir
* https://media.pragprog.com/titles/elixir/ElixirCheat.pdf

## Recipes
* http://elixir-recipes.github.io/
* 
https://github.com/oreillymedia/etudes-for-elixir

## Templates
* https://github.com/Financial-Times/aws-cf-elixir

## JSON Schema
* https://hexdocs.pm/json_schema/getting-started.html
* https://github.com/jonasschmidt/ex_json_schema

## UUID
* https://hexdocs.pm/uuid/UUID.html
* https://hexdocs.pm/ecto/Ecto.UUID.html

## I/O
* https://elixir-lang.org/getting-started/io-and-the-file-system.html
* https://hexdocs.pm/elixir/Port.html
* https://hexdocs.pm/porcelain/Porcelain.html

## CircleCI
* https://circleci.com/blog/the-missing-guide-to-elixir/
* https://circleci.com/docs/2.0/language-elixir/

## Raspberry Pi
* https://www.erlang-solutions.com/blog/installing-elixir-on-a-raspberry-pi-the-easy-way.html
* https://blog.differentpla.net/blog/2020/02/07/rpi-elixir/
* https://livebook.manning.com/book/the-little-elixir-and-otp-guidebook/appendix/
* https://blog.trueheart78.com/development-tools/2015/07/03/elixir-on-raspberry-pi.html

## OAuth Ueberauth
* https://thoughtbot.com/blog/authentication-in-elixir-web-applications-with-ueberauth-and-guardian-part-4
* https://alchemist.camp/episodes/ueberauth-oauth2-phoenix
* https://levelup.gitconnected.com/how-to-do-oauth-with-github-in-elixir-phoenix-1-5-c2bd5dc05cb1
* https://elixirschool.com/en/lessons/libraries/guardian/
* https://thoughtbot.com/blog/authentication-in-elixir-web-applications-with-guardian-part-2

## OIDC
* https://hexdocs.pm/openid_connect/readme.html
* https://github.com/DockYard/openid_connect

## Database Migration Ecto
* https://github.com/samsamai/ecto_immigrant
* https://hexdocs.pm/ecto_sql/Ecto.Migration.html
* http://elixirbridge.org/03_Intro_to_Phoenix/15-creating-a-migration.html
* https://thoughtbot.com/blog/why-ecto-s-way-of-storing-embedded-lists-of-maps-makes-querying-hard

## CSP
* https://github.com/costaraphael/cspex

## CORS
* https://hexdocs.pm/cors_plug/readme.html#content

## HTTPS
* https://hexdocs.pm/phoenix/Mix.Tasks.Phx.Gen.Cert.html
* https://hexdocs.pm/phoenix/using_ssl.html
* https://til.hashrocket.com/posts/b8p5oalouz--serve-phoenix-app-locally-with-https-

## FTP
* https://github.com/2trde/exftp

## SMTP
* https://hexdocs.pm/phoenix/1.3.0-rc.3/sending_email_with_smtp.html

## Logging
* https://timber.io/blog/the-ultimate-guide-to-logging-in-elixir/
* https://timber.io/blog/elixir-logger-and-the-power-of-metadata/
* https://blog.appsignal.com/2020/10/13/capabilities-of-elixir-logger.html