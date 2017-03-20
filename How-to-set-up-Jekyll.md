1. Update `.gitignore` to add

   ```sh
   # For Jekyll
   .jekyll-metadata
   ```

2. Update `Gemfile` to add

   ```sh
   gem "jekyll"
   ```

3. Update `Rakefile`

   ```sh
   task :build => ['jekyll:build', 'git:save_version']
   ```

4. Update Jekyll's `_config.yml` to exclude our extra files

   ```sh
   exclude:
     - README.md
     - vendor
     - .gitignore
     - Gemfile
     - Gemfile.lock
     - Rakefile
   ```
