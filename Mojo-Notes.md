<pre>
Mojolicious Notes:

Main Package:
- www/p5-Mojo

Dependencies:
- devel/p5-Data-Validate-IP
- security/p5-Crypt-SaltedHash
- devel/p5-Switch
Adding a full mojolicious app
- mojo generate app MyApp

Will create a directory structure like this

myapp                      # Application directory
|- script                  # Script directory
|  +- my_app               # Application script
|- lib                     # Library directory
|  |- MyApp.pm             # Application class
|  +- MyApp                # Application namespace
|     +- Controller        # Controller namespace
|        +- Example.pm     # Controller class
|- t                       # Test directory
|  +- basic.t              # Random test
|- log                     # Log directory
|  +- development.log      # Development mode log file
|- public                  # Static file directory (served automatically)
|  +- index.html           # Static HTML file
+- templates               # Template directory
   |- layouts              # Template directory for layouts
   |  +- default.html.ep   # Layout template
   +- example              # Template directory for "Example" controller
      +- welcome.html.ep   # Template for "welcome" action

********Extending the MyApp 5 simple steps:

1. Adding a Custom Model(for our business logic) e.g Utils.pm
- mkdir -p lib/MyApp/Model
Add Utils.pm in lib/MyApp/Model/ with the following required contents

## start Utils.pm
package MyApp::Model::Utils;            # package name

use strict;
use warnings;

sub new { bless {}, shift }             # blessing this class

sub getFruits                           # sample subroutine
{

    my @fruits = ('Apple', 'banana', 'melon');
    return @fruits;
}

1;                                      # required by perl in every module
## end

2. Include our model in our main application in lib/MyApp.pm
## start MyApp.pm
package MyApp;
use Mojo::Base 'Mojolicious';


use MyApp::Model::Utils;                # use our custom model

# This method will run once at server start
sub startup {
  my $self = shift;

  # Adding our model the the main application. This will make our Utils module available via $self->utils
  $self->helper(utils => sub { state $utils = MyApp::Model::Utils->new });

  # Documentation browser under "/perldoc"
  $self->plugin('PODRenderer');

  # Router
  my $r = $self->routes;

  # Normal route to controller
  $r->get('/')->to('example#welcome');
}

1;
## end

3. Create our Actions/Controller in lib/MyApp/Controller/Fruit.pm
### Fruit.pm
package MyApp::Controller::Fruit;                       # package name
use Mojo::Base 'Mojolicious::Controller';

# This action will render a template
sub fruit {
  my $self = shift;

  ## use own Utils sub routines
  my @fruits = $self->utils->getFruits();                       # calling getFruits() from our Utils.pm
  my $fruitstr = join(" ", @fruits);
  $self->stash(fruits => $fruitstr);
  my $fruit = $self->param('get');                      # param contains the url parameters e.g ?get=apple returns 'undef' if parameter is not found.

  if($fruit){
    $self->stash(fruit => $fruit);                      # self->stash adds data that can be parsed by template system.
  } else {
    $self->stash(fruit => '');
  }

  # Render template "fruit/fruit.html.ep" with message  # Next is to create fruit.html.ep in step 4
  $self->render(msg => 'Fruits Page');
}

1;
## end

4. create fruit.html.ep template in templates/fruit/fruit.html.ep
- mkdir -p templates/fruit      # we create this directory to match our Fruit.pm controller
## start fruit.html.ep
% layout 'default';             # load the default laylout in templates/layouts/
% title 'Fruits';               # set title
<h2><%= $msg %></h2>
<p>Available fruits: <%= $fruits %></p>
<p>Selected fruit: <%= $fruit %></p>

5. Add route to our fruits in MyApp.pm
## MyApp.pm
.....
  # Normal route to controller
  $r->get('/')->to('example#welcome');
  $r->get('/fruit')->to('fruit#fruit');         # /fruit will route to our Fruit.pm->fruit subroutine(fruit#fruit) mojo will then load the template fruit.html.ep automatically by matching the subroutine name.
.....
## end

******Adding Forms E.g Login form

1. Create our Login Model
Add Users.pm in lib/MyApp/Model/ with the following required contents
## start
package MyApp::Model::Users;

use strict;
use warnings;

my $USERS = {
  joel      => 'las3rs',
  marcus    => 'lulz',
  sebastian => 'secr3t',
  ricky     => 'pogi'
};

sub new { bless {}, shift }

sub check {
  my ($self, $user, $pass) = @_;

  # Success
  return 1 if $USERS->{$user} && $USERS->{$user} eq $pass;

  # Fail
  return undef;
}

1;
## end

2. Incude our Users model in the main application MyApp.pm
##
....
use MyApp::Model::Utils;
# add our mudule
use MyApp::Model::Users;

....
        $self->helper(utils => sub { state $utils = MyApp::Model::Utils->new });
                                # make our Users module available via $self->utils
        $self->helper(users => sub { state $users = MyApp::Model::Users->new });


                                ...
                                $r->get('/')->to('example#welcome');
        $r->any('/login')->to('login#login'); #add route(any - allows GET|POST), next(step 3) is create the controller#action
                                # add this after step 3 below to track loggedin sessions.
                                my $logged_in = $r->under('/')->to('login#logged_in');
                        $logged_in->get('/interface')->to('interface#interface');
...
##

3. Create controller module lib/MyApp/Controller/Login.pm
## start
package MyApp::Controller::Login;
use Mojo::Base 'Mojolicious::Controller';

sub login {
  my $self = shift;

  my $user = $self->param('username') || '';
  my $pass = $self->param('password') || '';
        $self->flash(message => 'Invalid username or password!');
  return $self->render unless $self->users->check($user, $pass);

  $self->session(user => $user);
  $self->flash(message => 'Thanks for logging in.');
  $self->redirect_to('/');
}

# this will track logged in session in conjunction with
# my $logged_in = $r->under('/')->to('login#logged_in');
#  $logged_in->get('/interface')->to('interface#interface');
# in MyApp.pm

sub logged_in {
  my $self = shift;
  return 1 if $self->session('user');
  $self->redirect_to('login');
  return undef;
}

sub logout {
  my $self = shift;
  $self->session(expires => 1);
  $self->redirect_to('/');
}

1;
## end


4. Create template. in templates/login/login.html.ep
## start

% layout 'default';
% title 'Login';
% if (my $msg = flash 'message') {
  <b class=error><%= $msg %></b><br>
% }
%= form_for 'login' => (method => 'POST') => begin
    %= label_for username => 'Username'
    %= text_field 'username'

    %= label_for password => 'Password'
    %= password_field 'password'

    %= submit_button 'Log in', class => 'btn'
% end
## end
</pre>