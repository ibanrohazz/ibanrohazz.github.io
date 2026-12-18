require "nokogiri"
require "uri"

SITE_DIR = File.expand_path("_site", __dir__)

desc "Build the Jekyll site"
task :build do
  sh "bundle exec jekyll build --strict_front_matter"
end

desc "Serve the Jekyll site locally with live reload"
task :serve do
  sh "bundle exec jekyll serve --livereload"
end

desc "Build and validate generated HTML, internal links, images, and assets"
task test: :build do
  errors = []

  required_files = %w[
    index.html
    projects/index.html
    projects/redcom-ai-module/index.html
    projects/canary-labs-axiom-integration/index.html
    projects/se-senior-project-portal/index.html
    projects/news-ai/index.html
    projects/one-stop-shop/index.html
    404.html
    assets/css/main.css
    sitemap.xml
    Author.jpg
    Resume.pdf
    favicon.ico
  ]

  required_files.each do |rel|
    path = File.join(SITE_DIR, rel)
    errors << "Missing required output file: #{rel}" unless File.exist?(path) && File.size(path) > 0
  end

  html_files = Dir.glob(File.join(SITE_DIR, "**", "*.html"))
  errors << "No HTML files generated in _site" if html_files.empty?

  html_files.each do |file|
    rel_file = file.sub("#{SITE_DIR}/", "")
    raw = File.read(file, encoding: "UTF-8")

    # Check for unrendered Liquid tags
    if raw.include?("{{") || raw.include?("{%")
      errors << "#{rel_file}: contains unrendered Liquid tags"
    end

    doc = Nokogiri::HTML5.parse(raw)

    # Validate title exists
    title = doc.at_css("title")&.text&.strip
    errors << "#{rel_file}: missing <title>" if title.nil? || title.empty?

    # Validate internal links, stylesheets, and images resolve inside _site
    checks = [
      ["a[href]", "href"],
      ["link[href]", "href"],
      ["img[src]", "src"],
      ["script[src]", "src"]
    ]

    checks.each do |selector, attr|
      doc.css(selector).each do |node|
        url = node[attr].to_s.strip
        next if url.empty? || url.start_with?("#", "mailto:", "tel:", "javascript:")

        # Skip external URLs (http/https/protocol-relative)
        if url.start_with?("http://", "https://", "//")
          # Allow canonical/feed/og URLs pointing to site.url
          next
        end

        clean_path = URI.parse(url).path
        next if clean_path.nil? || clean_path.empty?

        target = File.join(SITE_DIR, clean_path.sub(%r{^/}, ""))
        resolved = File.file?(target) || File.file?(File.join(target, "index.html"))
        unless resolved
          errors << "#{rel_file}: broken internal #{attr}='#{url}'"
        end
      end
    end

    # Validate images have alt attributes
    doc.css("img").each do |img|
      unless img.key?("alt")
        errors << "#{rel_file}: <img> missing alt attribute (src='#{img['src']}')"
      end
    end
  end

  if errors.any?
    warn "Site validation failed with #{errors.size} error(s):"
    errors.each { |e| warn "  - #{e}" }
    abort
  else
    puts "All checks passed! Validated #{html_files.size} HTML pages and #{required_files.size} required assets."
  end
end

task default: :test
