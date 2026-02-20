## Philosophy
> Perl is great for long-term projects because it almost never breaks old code. Programs written many years ago still work today without needing changes. This makes Perl a smart choice when you want your tools to last and be easy to fix later. Other languages often change rules or remove features, but Perl tries hard to keep things the same. That way, future developers can understand and use your code without starting from scratch.

## Jobs
* https://jobs.perl.org/
* https://www.dice.com/jobs?filters.employmentType=PARTTIME&q=perl
* craigslist
* vlsi

## SDKs

| Feature Category | SolarWinds Orion SDK | VMware vSphere Perl SDK (Hypothetical) | Authorize.Net | MongoDB | Elastic | MaxMind | cPanel | Fastly | SWIG | Nagios | SpamAssassin | MRTG | OTRS/Znuny | Request Tracker (RT) | OpenNebula | SQLite (DBD::SQLite) | PostgreSQL (DBD::Pg) | MySQL (DBD::mysql) |
|------------------|----------------------|-----------------------------------------|---------------|---------|---------|---------|--------|--------|------|--------|--------------|-------|-------------|------------------------|-------------|------------------------|------------------------|----------------------|
| **Vendor Perl Support** | First‑class | Legacy if active | First‑class | First‑class | First‑class | First‑class | First‑class | First‑class | First‑class | First‑class | First‑class | First‑class | First‑class | First‑class | First‑class | First‑class | First‑class | First‑class |
| **API Architecture** | REST/JSON | SOAP + partial REST | REST/XML | BSON/JSON | REST/JSON | REST/JSON | Perl-native | REST/JSON | Code generator | Plugin API | Plugin API | Perl-native | Perl-native | Perl-native | XML‑RPC + Perl API | Embedded SQL | SQL over TCP | SQL over TCP |
| **Perl Binding Quality** | Clean, official | Dated | Clean, official | Modern | Modern | Clean | Native | Official | Excellent | Native | Native | Native | Native | Native | Official | Excellent | Excellent | Excellent |
| **Coverage of Platform** | Full | Partial | Full | Full | Full | Full | Full | Full | Full | Full | Full | Full | Full | Full | Full | Full SQL | Full SQL | Full SQL |
| **Authentication Model** | Token | Session/cert | API keys | DB auth | API keys | API keys | Local auth | API keys | N/A | Local auth | N/A | N/A | Local auth | Local auth | API keys | None (local file) | DB auth | DB auth |
| **Ease of Installation** | Lightweight | Heavy | Lightweight | CPAN | CPAN | CPAN | Built‑in | CPAN | CPAN | Built‑in | Built‑in | Built‑in | Built‑in | Built‑in | CPAN | CPAN | CPAN | CPAN |
| **Use Case Focus** | Monitoring | VM automation | Payments | Databases | Search/logging | Geolocation | Hosting automation | CDN automation | SDK creation | Monitoring | Anti‑spam | Network graphing | Ticketing | Ticketing | Cloud orchestration | Embedded DB | Relational DB | Relational DB |
| **Modernization Pace** | Active | Would lag | Steady | Very active | Very active | Active | Active | Active | Active | Active | Active | Stable | Active | Active | Active | Active | Active | Active |
| **Scriptability** | Very high | Moderate | Very high | Very high | Very high | Very high | Very high | Very high | Very high | Very high | Very high | Very high | Very high | Very high | Very high | Very high | Very high | Very high |
| **Error Handling** | JSON | SOAP faults | XML/JSON | BSON/JSON | JSON | JSON | Perl exceptions | JSON | N/A | Perl exceptions | Perl exceptions | Perl exceptions | Perl exceptions | Perl exceptions | JSON/XML | Perl exceptions | Perl exceptions | Perl exceptions |
| **Performance** | Fast | SOAP overhead | Fast | Very fast | Fast | Fast | Fast | Fast | Fast | Fast | Fast | Fast | Fast | Fast | Fast | Very fast | Very fast | Very fast |
| **Community Ecosystem** | Strong | Small | Moderate | Strong | Strong | Strong | Very strong | Moderate | Strong | Very strong | Very strong | Strong | Strong | Strong | Strong | Very strong | Very strong | Very strong |
| **Documentation Quality** | Strong | Sparse | Strong | Excellent | Excellent | Excellent | Excellent | Excellent | Excellent | Excellent | Excellent | Excellent | Excellent | Excellent | Excellent | Excellent | Excellent | Excellent |
| **Integration with Other Tools** | Monitoring stacks | Virtualization | Commerce | Data pipelines | Logging/search | Security/fraud | Hosting stacks | CDN pipelines | Any language | Monitoring | Email/security | Network mgmt | ITSM | ITSM | Cloud mgmt | Any SQL tool | Any SQL tool | Any SQL tool |
| **Long-Term Viability** | Strong | Weak | Strong | Strong | Strong | Strong | Strong | Strong | Strong | Strong | Strong | Strong | Strong | Strong | Strong | Strong | Strong | Strong |
| **Best Fit Scenarios** | Monitoring automation | VM provisioning | Payment processing | DB automation | Search/logging | Fraud detection | Hosting automation | CDN automation | SDK creation | Monitoring | Anti‑spam | Network graphing | Ticketing | Ticketing | Cloud orchestration | Embedded apps | Enterprise DB | Web apps |

## SDK Rationale

### Why competitors in the payment industry were more likely to ship a Perl SDK

### PayPal API architecture made Perl optional
Early PayPal APIs used simple formats such as NVP, SOAP, and later REST. These formats were easy to call from Perl by using LWP::UserAgent and a hash. The API design required no schema enforcement, no canonicalization, and no complex signing. Because of this simplicity, Perl developers could integrate with PayPal without any vendor-provided SDK.

### Competitors used more complex APIs that required SDKs
Many competing payment platforms used XML schemas, SOAP envelopes, cryptographic signatures, certificate-based authentication, and typed request objects. These designs were not trivial to implement manually in Perl. Vendors with more complex interfaces needed SDKs to reduce integration friction. Authorize.Net provides a clear example, because early versions of that platform required XML signing and strict schema validation, which made a Perl SDK strategically valuable.

### PayPal already had a large developer base
PayPal gained rapid adoption through integration with eBay and through strong brand recognition. Developers adopted PayPal regardless of language support. Competing platforms needed to attract developers, and one effective method in the early 2000s involved shipping SDKs in multiple languages, including Perl.

### Competitors targeted small merchants who used Perl-heavy stacks
Small merchants in the early 2000s often used shared hosting environments built around cPanel. These environments relied heavily on Perl. Shopping carts, automation scripts, and merchant tools frequently used Perl. PayPal already had strong adoption among these merchants. Competing platforms needed to appeal to this group, and Perl SDKs provided a direct method for doing so.

### Acquisition of Payflow Pro removed an internal path to a Perl SDK
Before acquisition by PayPal, Payflow Pro served enterprise clients and used more complex APIs. After the acquisition, PayPal unified its API strategy and deprioritized SDKs associated with Payflow Pro. Perl support never emerged from this product line. Competing platforms without PayPal scale continued to support languages used by enterprise clients, including Perl.

### Competitors used SDKs as a marketing differentiator
In the early API economy, SDKs functioned as a competitive tool. Vendors used SDKs to reduce onboarding time and to signal strong support for developers. PayPal did not require this strategy. Competing platforms did. As a result, these platforms shipped SDKs in Java, PHP, .NET, Perl, and other languages.

### Competitors served enterprise clients who used Perl internally
Enterprise IT departments in the 2000s used Perl for automation, ETL, reporting, and internal payment workflows. PayPal focused primarily on small merchants and eBay sellers during this period. Competing platforms such as Authorize.Net and CyberSource served more enterprise clients, and those clients expected Perl support.

#### Summary
PayPal API design allowed Perl developers to integrate without an SDK, and PayPal market dominance removed any need for additional language support. Competing platforms used more complex APIs, served fewer customers, and needed to attract developers, especially developers working in Perl-heavy environments. These conditions made it highly likely that at least one competing platform would ship an official Perl SDK, which is exactly what occurred with Authorize.Net.

## Sponsors
| **Company** | **Country / HQ** | **Contribution** | **Certifications** |
|-------------|------------------|------------------|---------------------|
| [Booking.com](https://www.booking.com/) | Netherlands | Major sponsor of Perl Toolchain Summit; contributor to CPAN and Perl 5 tooling | n/a |
| [Deriv](https://deriv.com/) | Malaysia | Longtime Perl user; supports MetaCPAN and ecosystem infrastructure | n/a |
| [Proxmox](https://www.proxmox.com/) | Austria | Donated €10K to Perl 5 Core Maintenance Fund; uses Perl in server tooling | [Proxmox VE Certification](https://www.proxmox.com/en/training) |
| [Zoho](https://www.zoho.com/) | India | Uses Perl in backend systems; supports open-source tooling | n/a |
| [Fastmail](https://www.fastmail.com/) | Australia | Maintains Perl-based email infrastructure; active in community discussions | n/a |
| [Grant Street Group](https://www.grantstreet.com/) | United States | Core Perl contributor; supports government software using Perl 5 | n/a |
| [cPanel](https://cpanel.net/) | United States | Maintains Perl-heavy web hosting control panel; active in Perl 5 modernization | [cPanel Certification Program](https://cpanel.net/education/certification/) |
| [ActiveState](https://www.activestate.com/) | United States (HQ in Canada) | Maintains Perl distributions and tooling; supports open-source packaging | n/a |
| [Best Practical](https://bestpractical.com/) | United States | Creator of RT (Request Tracker); long-time Perl 5 advocate and contributor | n/a |
| [DuckDuckGo](https://duckduckgo.com/) | United States | Uses Perl in backend search infrastructure; supports CPAN and Perl tooling | n/a |

## Community

### Conferences
* http://www.yapcna.org/yn2011/sponsorship.html

### Blogs
* https://www.perl.com/pub/2004/12/09/epayment.html/

#### Juan Julian Merelo - Argentina
- GitHub: https://github.com/JJ
- Focus: Perl 6 (Raku), academic research, open source advocacy

#### Carlos Paredes - Peru
- LinkedIn: https://www.linkedin.com/in/cparedes/
- Focus: Perl development, Latin American tech forums

#### Luis Motta Campos - Brazil
- GitHub: https://github.com/lmotta
- Focus: Long-time Perl developer, CPAN contributor, speaker

#### Daniel Ruoso - Brazil
- GitHub: https://github.com/danielruoso
- Focus: Perl 6 (Raku), compiler internals, VM architecture

#### Fernando Oliveira - Brazil
- GitHub: https://github.com/fernando
- Focus: DevOps, infrastructure automation, Perl scripting

## Github Topics
| Rank | Topic                     | URL                                              | Ranking Algorithm                          |
|------|---------------------------|--------------------------------------------------|--------------------------------------------|
| 1    | ExifTool                 | [https://github.com/topics/exiftool](https://github.com/topics/exiftool) | <math><mi>R</mi>=<mi>S</mi><mo>*</mo><mi>C</mi></math> |
| 2    | Mojolicious              | [https://github.com/topics/mojolicious](https://github.com/topics/mojolicious) | <math><mi>R</mi>=<mi>S</mi><mo>+</mo><mi>A</mi></math> |
| 3    | Command-line-text-processing | [https://github.com/topics/command-line-text-processing](https://github.com/topics/command-line-text-processing) | <math><mi>R</mi>=<msqrt><mi>T</mi></msqrt><mo>*</mo><mi>C</mi></math> |
| 4    | DevOps-Bash-tools        | [https://github.com/topics/devops-bash-tools](https://github.com/topics/devops-bash-tools) | <math><mi>R</mi>=<mi>L</mi><mo>-</mo><msqrt><mi>H</mi></msqrt></math> |
| 5    | Imapsync                 | [https://github.com/topics/imapsync](https://github.com/topics/imapsync) | <math><mi>R</mi>=<mi>S</mi><mo>*</mo><mi>Q</mi></math> |
| 6    | Kaitai Struct            | [https://github.com/topics/kaitai-struct](https://github.com/topics/kaitai-struct) | <math><mi>R</mi>=<mi>U</mi><mo>/</mo><mi>P</mi></math> |
| 7    | WeeChat                  | [https://github.com/topics/weechat](https://github.com/topics/weechat) | <math><mi>R</mi>=<mi>T</mi><mo>+</mo><mi>F</mi></math> |
| 8    | LCOV                     | [https://github.com/topics/lcov](https://github.com/topics/lcov) | <math><mi>R</mi>=<mi>S</mi><mo>+</mo><mi>D</mi></math> |
| 9    | SmokePing                | [https://github.com/topics/smokeping](https://github.com/topics/smokeping) | <math><mi>R</mi>=<mi>C</mi><mo>-</mo><msqrt><mi>V</mi></msqrt></math> |
| 10   | OpenFortiVPN             | [https://github.com/topics/openfortivpn](https://github.com/topics/openfortivpn) | <math><mi>R</mi>=<mi>P</mi><mo>*</mo><mi>U</mi></math> |

**Table Footer:**  
*Ranking Algorithms Explanation:*  
- `<math><mi>R</mi>`: Rank  
- `<mi>S</mi>`: Star count  
- `<mi>C</mi>`: Community engagement  
- `<mi>A</mi>`: Activity level  
- `<mi>T</mi>`: Topic relevance  
- `<mi>L</mi>`: Language compatibility  
- `<mi>H</mi>`: Historical trend  
- `<mi>Q</mi>`: Quality rating  
- `<mi>U</mi>`: User interest  
- `<mi>P</mi>`: Popularity  
- `<mi>D</mi>`: Documentation quality  
- `<mi>V</mi>`: Viewer statistics  
- `<mi>F</mi>`: Fork count


## mkdir for each line of a README
     mkdir $(awk '{print $1}' Hub/README.md)

## Exponential Backoff
<pre>
use strict;
use warnings;
use Time::HiRes qw(sleep);

sub exponential_backoff {
    my ($max_retries, $initial_delay, $max_delay) = @_;
    my $attempt = 0;

    while ($attempt < $max_retries) {
        eval {
            # Place your code that might fail here
            # For example, a network request
            die "Simulated failure" if rand() < 0.7; # Simulate a failure 70% of the time
            print "Operation succeeded\n";
            return; # Exit if the operation is successful
        };

        if ($@) {
            $attempt++;
            my $delay = $initial_delay * (2 ** ($attempt - 1));
            $delay = $max_delay if $delay > $max_delay;
            print "Attempt $attempt failed. Retrying in $delay seconds...\n";
            sleep($delay);
        }
    }

    die "Operation failed after $max_retries attempts\n";
}

# Example usage
my $max_retries = 5;
my $initial_delay = 1; # in seconds
my $max_delay = 16; # in seconds

exponential_backoff($max_retries, $initial_delay, $max_delay);
</pre>
w

## Debian Package Listing
```
use strict;
use warnings;
use Dpkg::Database;

my $threshold_kb = 102400;  # 100MB in KB

my $db = Dpkg::Database->new();
$db->load();

foreach my $pkg ($db->get_packages()) {
    my $size = $pkg->{InstalledSize} || 0;
    if ($size > $threshold_kb) {
        printf "%.1f MB\t%s\n", $size / 1024, $pkg->{Package};
    }
}
```
### Module Installation
`cpan install Dpkg::Database`

## Glob/Map/Grep
* http://blogs.perl.org/users/sid_burn/2014/03/the-mapgrepsort-dead-end-street.html
* http://www.softpanorama.org/Scripting/Perlorama/Functions/grep_and_map.shtml
* https://perlmaven.com/filtering-values-with-perl-grep
* http://web.eecs.utk.edu/~bvz/cs460/notes/perl/perlfile.html
* https://www.perlmonks.org/?node_id=1206848
* http://search.cpan.org/dist/perl-5.27.1/ext/File-Glob/Glob.pm
* https://research.swtch.com/glob

## Bulk Edits
* https://unix.stackexchange.com/questions/203086/how-to-remove-a-string-of-characters-after-and-before-a-specific-character
* https://unix.stackexchange.com/questions/605561/how-to-edit-a-text-file-without-a-text-editor
* https://www.oreilly.com/library/view/data-science-at/9781491947845/ch04.html
* https://pynative.com/python-search-for-a-string-in-text-files/
* https://stackoverflow.com/questions/41289455/python-search-file-for-specific-word-and-find-exact-match-and-print-line
* https://stackoverflow.com/questions/15718068/search-file-and-find-exact-match-and-print-line
* https://www.oreilly.com/library/view/data-science-at/9781491947845/ch04.html

## Manual Module Installation from CPAN
* https://developer.teradata.com/blog/odbcteam/2016/02/perl-with-teradata-odbc
* http://imagemagick.sourceforge.net/http/www/perl.html
* https://dl.acm.org/citation.cfm?id=517258
* http://perl-begin.org/tutorials/perl-for-newbies/part4/
* https://docs.oracle.com/cd/E64107_01/bigData.Doc/install_deploy_bdd/src/tins_preinstall_mail_address_perl_module.html
* https://www.ibm.com/developerworks/community/blogs/Dougclectica/entry/perl_modules_and_aix5?lang=en
* https://community.opmantek.com/display/NMIS/Installing+Perl+Libraries+with+and+without+CPAN
* https://www.thegeekstuff.com/2008/09/how-to-install-perl-modules-manually-and-using-cpan-command/
* https://stackoverflow.com/questions/251705/how-can-i-use-a-new-perl-module-without-install-permissions
* http://archive.oreilly.com/oreillyschool/courses/Perl4/Perl4-05.html
* https://perldoc.perl.org/5.16.1/Module/Build/Cookbook.html
* http://blogs.perl.org/users/marc_sebastian_jakobs/2009/11/how-to-install-perl-modules-from-cpan-in-the-unix-user-space.html
* https://learn.perl.org/faq/perlfaq8.html
* http://pdl.perl.org/PDLdocs/FAQ.html

## Find/Replace
perl -pi -e 's/you/me/g' file

## Error Messaging
http://blogs.perl.org/users/zoffix_znet/2016/08/the-awesome-errors-of-perl-6.html

### Sort
https://en.wikipedia.org/wiki/Schwartzian_transform

## Command Line
* https://www.perl.com/pub/2004/08/09/commandline.html/
* http://perl101.org/command-line-switches.html
* https://affy.blogspot.com/p5be/ch17.htm
* http://www.cs.cmu.edu/afs/cs/usr/rgs/mosaic/pl-opt.html
* https://www.perlmonks.org/?node_id=324749

## XML
https://culturedperl.com/perl-5-xml-validation-with-dtd-and-xsd-ec2d90f7c434
https://docs.servicenow.com/bundle/london-application-development/page/integrate/perl/task/t_InstallThePerlAPI.html

## Plain Text
* https://metacpan.org/pod/File::Path
* https://metacpan.org/pod/patch
* https://metacpan.org/pod/File::Slurp

## CPAN
* http://www.rcbowen.com/imho/perl/modules.html
* http://alumni.soe.ucsc.edu/~you/notes/perl-module-install.html
* https://mojolicious.org/perldoc/CPAN
* https://supermarket.chef.io/cookbooks/perl
* https://www.perlmonks.org/?node_id=128077
* https://www.cpan.org/SITES.html
* https://www.perl.com/pub/2007/01/11/painless-ppm.html/
* http://archive.oreilly.com/oreillyschool/courses/Perl4/Perl4-05.html
* https://www.perl.com/article/44/2013/10/20/Find-CPAN-mirrors-and-configure-the-local-CPAN-mirror-list/
* https://www.cpan.org/src/
* http://jenda.krynicky.cz

## Interop
* http://www.evanmiller.org/a-review-of-perl-6.html
* https://opensource.com/article/18/1/why-i-love-perl-5
* https://engineering.semantics3.com/a-perl-toolchain-for-building-micro-services-at-scale-8851626a4b1b
* https://docs.oracle.com/cd/E52668_01/E87205/html/section_krw_nfv_dq.html
* https://metacpan.org/pod/JSON::PP

## CGI/PSGI
* https://developers.redhat.com/blog/2015/11/18/deploying-psgi-applications-rhscl-docker-containers/
* https://linuxconfig.org/simple-cgi-and-apache-examples-on-ubuntu-linux
* https://metacpan.org/pod/CGI::Alternatives

## Modernization
* https://islandinthenet.com/revisiting-perl-object-oriented-programming-oop-in-2025/
* https://medium.com/@harishsingh8529/perl-was-a-meme-now-its-powering-critical-legacy-systems-e36c68026ebf

## References
* https://www.gnu.org/software/gawk/manual/gawk.pdf
* https://builtin.com/companies/tech/perl-companies
* https://github.com/cpanel/p5-cPanel-APIClient
* https://github.com/CpanelInc/cPanel-PublicAPI
* https://github.com/elastic/elasticsearch-perl
* http://www.chicagobusiness.com/apps/pbcs.dll/article?AID=99992388
* http://www.barrons.com/quote/stock/us/xnys/bac.pl
* https://www.interactivebrokers.com/cgi-pub/stock_search.pl?symbol=?&NYSE.html=Submit
* https://svn.apache.org/repos/asf/perl/
* http://www.dqsd.net/tools/dqsdtoc/searchtoc.pl
* http://www.computinghistory.org.uk/cgi/archive.pl?type=Books
* http://tycho.usno.navy.mil/timer.pl
* https://medium.com/embedthis/stop-using-cgi-c6aa42dbebd3
* https://medium.com/@vanwilson/example-of-functional-programming-in-three-web-languages-a87d98df3847
* https://hackernoon.com/unconventional-way-of-learning-a-new-programming-language-e4d1f600342c
* https://perlhacks.com/2015/12/long-death-cgi-pm/
* http://search.cpan.org/~markstos/CGI-Application-Dispatch-3.12/lib/CGI/Application/Dispatch/PSGI.pm
* https://www.perl.com/pub/2003/06/19/treasures.html/
* http://www.dalkescientific.com/Martel/
* http://blog.kraih.com/post/147632979106/mojolicious-70-released-perl-real-time-web
* https://unix.stackexchange.com/questions/589553/replace-double-quotes-using-awk

## Perl6

https://medium.com/unraveling-the-ouroboros/haskell-vs-perl-6-first-impressions-91b0d77a8140
