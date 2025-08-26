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


## References
* http://blogs.perl.org/users/sergey_kolychev/2017/02/machine-learning-in-perl.html
* https://metacpan.org/pod/AI::NeuralNet::Simple
* https://www.perlmonks.org/?node_id=178465
* http://www.eng.auburn.edu/~wilambm/pap/2011/K10148_C065.pdf