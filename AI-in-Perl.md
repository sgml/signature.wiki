## Refactoring for Clarity
### Before
```
my $text = "Order ID: 12345, Date: 2025-10-04, Status: Confirmed";

if ($text =~ /Order\sID:\s(?<order_id>\d+),\sDate:\s(?<date>\d{4}-\d{2}-\d{2}),\sStatus:\s(?<status>\w+)/) {
    print "Order ID: $+{order_id}\n";
    print "Date: $+{date}\n";
    print "Status: $+{status}\n";
}
```

### After
```
my $text = "Order ID: 12345, Date: 2025-10-04, Status: Confirmed";

if ($text =~ /
    Order         # literal 'Order'
    \s            # single whitespace
    ID:           # literal 'ID:'
    \s            # single whitespace
    (?<order_id>  # named capture group 'order_id'
        \d+       # one or more digits
    )
    ,             # literal comma
    \s            # single whitespace
    Date:         # literal 'Date:'
    \s            # single whitespace
    (?<date>      # named capture group 'date'
        \d{4}     # four digits (year)
        -         # literal hyphen
        \d{2}     # two digits (month)
        -         # literal hyphen
        \d{2}     # two digits (day)
    )
    ,             # literal comma
    \s            # single whitespace
    Status:       # literal 'Status:'
    \s            # single whitespace
    (?<status>    # named capture group 'status'
        \w+       # one or more word characters
    )
/x) {
    print "Order ID: $+{order_id}\n";
    print "Date: $+{date}\n";
    print "Status: $+{status}\n";
}
```
## Sponsors
### Technical & Infrastructure Sponsors
- [Fastmail](https://www.fastmail.com/)
  - [authentication_milter](https://github.com/fastmail/authentication_milter) — SPF/DKIM/DMARC email auth
  - [Moonpig](https://github.com/fastmail/Moonpig) — billing system in Perl
  - [JMAP-Tester](https://github.com/fastmail/JMAP-Tester) — JMAP testing client
  - [Mail-AuthenticationResults](https://github.com/fastmail/Mail-AuthenticationResults) — parser for email auth headers

- [DuckDuckGo](https://duckduckgo.com/)
  - No public Perl repos found on GitHub

- [Best Practical Solutions](https://bestpractical.com/)
  - [RT: Request Tracker](https://github.com/bestpractical/rt) — ticketing system in Perl
  - [Prophet](https://github.com/bestpractical/prophet) — distributed database in Perl
  - [Shipwright](https://github.com/bestpractical/shipwright) — Perl-based build system

- [ServerCentral](https://www.servercentral.com/)
  - No public Perl repos found on GitHub

- [Liquid Web](https://www.liquidweb.com/)
  - No public Perl repos found on GitHub

- [Linode](https://www.linode.com/)
  - No Perl-specific repos; mostly Go and Python projects on [GitHub](https://github.com/linode)

## Education & Training Sponsors
- [Stonehenge Consulting](https://www.stonehenge.com/)
  - No dedicated GitHub org; Randal Schwartz contributes to [perl.org](https://www.perl.org/) and authored [Learning Perl](https://www.oreilly.com/pub/au/335)

- [Perl School](https://perlschool.co.uk/)
  - No GitHub org found

- [Geekuni](https://geekuni.com/)
  - No public GitHub org found

- [O'Reilly Media](https://www.oreilly.com/)
  - No Perl repos; publishes Perl books like [Programming Perl](https://github.com/mightyhorst/tech-books/blob/master/OReilly.Programming.Perl%20.pdf)

## Corporate & Financial Sponsors
- [Craigslist](https://www.craigslist.org/)
  - [mcp](https://github.com/craigslist/mcp) — memcache clustered proxy in Perl
  - [perl-CLBlob-Client](https://github.com/craigslist/perl-CLBlob-Client) — blob client
  - [perl-Config-MultiJSON](https://github.com/craigslist/perl-Config-MultiJSON) — config loader
  - [html-lint](https://github.com/craigslist/html-lint) — HTML::Lint fork

- [WEX Inc.](https://www.wexinc.com/)
  - No public Perl repos found on GitHub

- [Strato AG](https://www.strato.com/)
  - No public GitHub org found

- [ElasticHosts](https://www.elastichosts.com/)
  - No public GitHub org found

## Tooling & DevOps Sponsors
- [Shadowcat Systems](https://shadowcat.co.uk/)
  - [App-MyPerl](https://github.com/shadowcat-mst/App-MyPerl) — per-project Perl defaults

- [Eligo Recruitment](https://www.eligo.co.uk/)
  - No GitHub org; active in Perl hiring and community events

- [SureVoIP](https://www.surevoip.co.uk/)
  - No public GitHub org found

## Community & Ecosystem Sponsors
- [The Perl Foundation (TPF)](https://www.perlfoundation.org/)
  - No centralized GitHub org; supports many Perl projects

- [MetaCPAN](https://metacpan.org/)
  - [metacpan-web](https://github.com/metacpan/metacpan-web) — web interface
  - [metacpan-api](https://github.com/metacpan/metacpan-api) — open CPAN API
  - [metacpan-docker](https://github.com/metacpan/metacpan-docker) — Docker configs
  - [metacpan-examples](https://github.com/metacpan/metacpan-examples) — sample code

- [Perl Mongers Groups](https://www.pm.org/)
  - No unified GitHub org; local chapters maintain independent repos


## Opportunities
* https://www.perlmodules.net/
* https://perltoolchainsummit.org/pts2025/sponsors.html
* https://perlhacks.com/2025/04/finding-cool-stuff-with-chatgpt/

## Courses
* https://www.onsight.com/training/cgi_using_perl_training/

## Code Review
* URL: https://github.com/pplu/aws-sdk-perl/blob/32162669277ccc789e113361d7802af83ecfeb98/builder-lib/Paws/API/Builder.pm#L31C3-L31C123
* Question: `what does this line in builder-lib directory on the perl sdk for AWS do?`
* Code: 
<pre>
has service_full_name => (is => 'ro', lazy => 1, default => sub { $_[0]->api_struct->{metadata}->{ serviceFullName } });
</pre>

### Answer from AI

This line of code is defining an attribute service_full_name for a Perl object using the Moose object system. Here's what each part does:

- has service_full_name: This is defining an attribute named service_full_name for the object.

- (is => 'ro'): This is setting the attribute to be read-only (ro). This means that once a value has been assigned to service_full_name, it cannot be changed.

- lazy => 1: This is a Moose feature that delays the calculation of the default value until it is actually needed. This can be useful if calculating the default value is computationally expensive.

- default => sub { $_[0]->api_struct->{metadata}->{ serviceFullName } }: This is setting the default value of service_full_name to be the serviceFullName from the metadata of the api_struct of the object. The api_struct is likely another attribute of the object that contains API information.

So, in summary, this line is creating a read-only attribute service_full_name for an object, whose value is lazily loaded from the serviceFullName metadata of the object's api_struct. This is likely used to store the full name of the AWS service that the object is interacting with. The full name is probably defined in the botocore definitions and is used for display or identification purposes.

## Analogous Stacks
### Flink
```
   Flink Analog: Stream Processor via Filter::Simple + Text::CSV_XS

+------------------+
|  Stream Source   |
| (tail -f, socket)|
+------------------+
         |
         v
+------------------+
|   Line Buffer    |
| (Buffered I/O)   |
+------------------+
         |
         v
+------------------+
| Parser / Filter  |
| (CSV, Regex)     |
+------------------+
         |
         v
+------------------+
|  Transformer     |
| (map, grep, etc.)|
+------------------+
         |
         v
+------------------+
|   Output Sink    |
| (File, DB, stdout)|
+------------------+
```

### Kafka
```
        Kafka Analog: Event Bus via POE + Log::Dispatch

+------------------+
|  Event Producer  |
|  (Syslog, TCP)   |
+------------------+
         |
         v
+------------------+
|   POE::Session   |
| (Event Dispatch) |
+------------------+
         |
         v
+--------------------------+
| Log::Dispatch / PubSub   |
| (Routing & Persistence)  |
+--------------------------+
         |
         v
+------------------+
|  Event Consumer  |
|  (Daemon, Logger)|
+------------------+

```

### Airflow 
```
     Airflow Analog: Workflow DAG via Schedule::Cron + Workflow

+------------------+
|  Schedule::Cron  |
| (Time Trigger)   |
+------------------+
         |
         v
+------------------+
|  DAG Resolver    |
| (Graph::Directed)|
+------------------+
         |
         v
+------------------+
| Workflow Engine  |
|   (State Logic)  |
+------------------+
         |
         v
+------------------+
|  Task Executor   |
| (system(), Daemon)|
+------------------+
         |
         v
+------------------+
|   Audit Logger   |
| (Pod::Usage, Log)|
+------------------+

```

## References
* http://blogs.perl.org/users/sergey_kolychev/2017/02/machine-learning-in-perl.html
* https://metacpan.org/pod/AI::NeuralNet::Simple
* https://www.perlmonks.org/?node_id=178465
* http://www.eng.auburn.edu/~wilambm/pap/2011/K10148_C065.pdf