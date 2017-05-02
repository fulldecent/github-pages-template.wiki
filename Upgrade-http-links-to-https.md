We want to upgrade `http://` links on our website to be `https://`. 

This tool will find all `http://` links and see if it the page is also accessable at `https://`, if so it will update the HTML files to use the new link.

# The script — `replacer.rb`

```ruby
# Usage: ruby replacer.rb < LIST_OF_HTTP_LINKS
#
# This tool will see if https version of link is valid,
# if so, it will replace http links to https in this directory

index_start = 1

$stdin.each_line do |http_url|
  next if index_start > $stdin.lineno
  http_url.chomp!
  https_url = http_url.gsub(/^http:/, 'https:')

  puts "#{$stdin.lineno}: Checking #{https_url}"
  code = `curl --output /dev/null --silent --location --user-agent "Mozilla/5.0 (iPhone; U; CPU iPhone OS 4_3_3 like Mac OS X; en-us) AppleWebKit/533.17.9 (KHTML, like Gecko) Version/5.0.2 Mobile/8J2 Safari/6533.18.5" --write-out \%{http_code} "#{https_url}"`
  puts code
  if code != '200'
    puts 'NOT OK'
    next
  end
  puts "OK"

  %[ "find . ! -path \"./images/*\" ! -path \"./.idea/*\" ! -path \"./.git/*\" ! -path \"./_site/*\" -type f -print0 | xargs -0 sed -i '' 's,#{http_url},#{https_url},g'" ]
end
```

# Instruction

**Don't run this on windows, it will corrupt your git repository!**

1. Check out website code

```
git clone git@github.com:fulldecent/mtssites.git
cd mtssites
```

1. Save the `replacer.rb` script outsite of project directory

```
cp replacer.rb ..
```

1. Checkout a branch

```
git checkout acls.net
```

1. Save list of http links outside the project directory

```
git grep -h http . | egrep -ohI "http://[^ \"/']+" | sort -u > ../http-links.txt
```

1. Run the script

```
ruby ../replacer < ../http-links.txt
```