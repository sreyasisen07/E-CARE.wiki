# Unit Testing Tool: (PHPUnit)

PHPUnit is one of the oldest and most well-known unit testing packages for PHP. It is primarily designed for unit testing, which means testing your code in the smallest components possible, but it is also incredibly flexible and can be used for a lot more than just unit testing.
PHPUnit includes a lot of simple and flexible assertions that allow you to easily test your code, which works really well when you are testing specific components. It does mean, however, that testing more advanced code such as controllers and form submission validation can be a lot more complicated.
To help make things easier for developers, the Laravel PHP framework includes a collection of application test helpers, which allow you to write very simple PHPUnit tests to test complex parts of your application.

## Installation Process:

Globally installing the PHAR involves the same procedure as manually installing Composer on Windows:

1. Create a directory for PHP binaries; e.g., C:\bin

2. Append ;C:\bin to your PATH environment variable (related help)

3. Download https://phar.phpunit.de/phpunit-6.5.phar and save the file as C:\bin\phpunit.phar

4. Open a command line (e.g., press Windows+R » type cmd » ENTER)

5. Create a wrapping batch script (results in C:\bin\phpunit.cmd):

           * C:\Users\username> cd C:\bin
           * C:\bin> echo @php "%~dp0phpunit.phar" %* > phpunit.cmd
           * C:\bin> exit

6. Open a new command line and confirm that you can execute PHPUnit from any path:

           * C:\Users\username> phpunit --version
           * PHPUnit x.y.z by Sebastian Bergmann and contributors.

For Cygwin and/or MingW32 (e.g., TortoiseGit) shell environments, you may skip step 5. above, simply save the file as phpunit (without .phar extension), and make it executable via chmod 775 phpunit.



## Follow the steps showed in the YouTube Video (Link Given)
   Link: [Installation](https://youtu.be/fYuVyQC-edQ) 