<pre>
# SCL init
sclo-ror42

# round 1
rubygem-actionpack
rubygem-actionview
rubygem-atomic
rubygem-arel
rubygem-bacon
rubygem-builder
rubygem-coffee-script-source
rubygem-concurrent-ruby
rubygem-diff-lcs
rubygem-erubis
rubygem-journey
rubygem-jquery-rails
rubygem-metaclass
rubygem-mime-types
rubygem-mongo
rubygem-nokogiri
rubygem-polyglot
rubygem-rack-protection
rubygem-rails
rubygem-rails-deprecated_sanitizer
rubygem-railties
rubygem-ref
rubygem-rr
rubygem-rspec
rubygem-rspec-core
rubygem-rspec-expectations
rubygem-rspec-mocks
rubygem-sass
rubygem-sdoc
rubygem-sinatra
rubygem-sqlite3
rubygem-spring
rubygem-test_declarative
rubygem-thread_safe
rubygem-turbolinks

# round 2
# bug here, as mocha needs introspection
rubygem-bcrypt
rubygem-introspection
rubygem-loofah
rubygem-mail
rubygem-mocha
rubygem-multi_json
rubygem-rack
rubygem-therubyracer
rubygem-tilt
rubygem-tzinfo

# round 3
rubygem-execjs
rubygem-dalli
rubygem-i18n
rubygem-rack-cache
rubygem-rack-test

# round 4
rubygem-activesupport
rubygem-coffee-script
rubygem-ejs
rubygem-uglifier

# round 5
rubygem-activemodel
rubygem-bson
rubygem-rails-dom-testing
rubygem-sprockets

# round 6
rubygem-activerecord
rubygem-bson_ext
rubygem-rails-html-sanitizer

# round 7
rubygem-globalid
rubygem-sprockets-rails

# round 8
rubygem-activejob
rubygem-coffee-rails

# round 9
rubygem-actionmailer

# round 10
rubygem-jbuilder
rubygem-sass-rails
</pre>

After the main builds, disable bootstraps:

* rubygem-actionpack (#7)
* rubygem-actionview (#3)
* rubygem-dalli (#5)
* rubygem-diff-lcs
* rubygem-rack-protection
* rubygem-rails-deprecated_sanitizer
* rubygem-railties (#6)
* rubygem-rspec-expectations
* rubygem-rspec-mocks
* rubygem-sinatra