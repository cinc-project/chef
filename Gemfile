source "https://rubygems.org"

gem "chef", path: "."

gem "ohai", git: "https://github.com/chef/ohai.git", branch: "main"

gem "cheffish", git: "https://github.com/chef/cheffish.git", branch: "main"

# Upstream PR for 3.1 updates: https://github.com/rest-client/rest-client/pull/781
# Using our fork until they accept it.
gem "rest-client", git: "https://github.com/chef/rest-client", branch: "jfm/ucrt_update1"

gem "ffi", ">= 1.15.5", force_ruby_platform: true

# unf_ext must come from rubygems.org: rubygems.cinc.sh hosts a stale 0.0.7.2,
# and bundler binds an undeclared indirect dependency to a scoped source that
# contains it, which then cannot satisfy the gemspec's ~> 0.0.9.1 pin.
gem "unf_ext"

# chef-licensing leaves faraday-http-cache unconstrained; 2.8.0 is the first
# release with the GHSA-p8jg-8p9f-pgmr / GHSA-c33f-42f2-gwcc cache fixes.
gem "faraday-http-cache", ">= 2.8.0"

# addressable 2.10.0 fixes fifteen more advisories on top of 2.9.1's seven, none
# above Medium (CVE-2026-141525 to -141528, CVE-2026-141538 and others).
gem "addressable", ">= 2.10.0"
# rubyzip 3.7.1 to 3.10.2 fix twelve advisories for crafted zip files, three of them
# High (GHSA-fmhr-2h97-2qjq, GHSA-9xw7-rf29-fwjf, GHSA-6vq2-q327-4f65).
gem "rubyzip", ">= 3.10.2"
# rubyntlm 0.6.6 fixes the NTLMv2 verification bypass (GHSA-cx24-f932-rr55);
# 0.6.6 and 0.6.7 shipped broken, so 0.6.8 is the floor.
gem "rubyntlm", ">= 0.6.8"
# net-ssh 7.3.5 fixes seven advisories: host certificates (GHSA-vxj5-fg65-x765,
# already in 7.3.4), ProxyCommand, agent forwarding, and DoS by servers or keys;
# 7.3.8 completes 7.3.5's ProxyJump fix (GHSA-g2r2-x3p2-5677).
gem "net-ssh", ">= 7.3.8"
# rack 3.2.8 fixes the multipart, Host header and Rack::Static advisories
# (GHSA-5v64-555j-wjxm and others) in the server chef-zero runs on.
gem "rack", ">= 3.2.8"

gem "chef-utils", path: File.expand_path("chef-utils", __dir__) if File.exist?(File.expand_path("chef-utils", __dir__))
gem "chef-config", path: File.expand_path("chef-config", __dir__) if File.exist?(File.expand_path("chef-config", __dir__))

# required for FIPS or bundler will pick up default openssl
install_if -> { !Gem.platforms.any? { |platform| !platform.is_a?(String) && platform.os == "darwin" } } do
  gem "openssl", "= 3.3.3"
end

if File.exist?(File.expand_path("chef-bin", __dir__))
  # bundling in a git checkout
  gem "chef-bin", path: File.expand_path("chef-bin", __dir__)
else
  # bundling in packaging
  gem "chef-bin" # rubocop:disable Bundler/DuplicatedGem
end

group(:packaging) do
  gem "appbundler"
  gem "rb-readline"
  gem "cinc-auditor-core-bin", "= 7.2.1", # need to provide the binaries for inspec
    source: "https://rubygems.cinc.sh"
  gem "inspec-core", source: "https://rubygems.cinc.sh"
  gem "chef-vault"
  gem "chef-zero", source: "https://rubygems.cinc.sh"
end

gem "repl_type_completor", "~> 0.1.15" # deprecation warnings in chef-shell

group(:packaging, :pry) do
  # Locked because pry-byebug is broken with 13+.
  # some work is ongoing? https://github.com/deivid-rodriguez/pry-byebug/issues/343
  gem "pry", "~> 0.16.1"
  # byebug does not install on freebsd on ruby 3.0
  install_if -> { !RUBY_PLATFORM.match?(/freebsd/i) } do
    gem "pry-byebug"
  end
  gem "pry-stack_explorer"
end

# Everything except Windows
group(:ruby_shadow) do
  install_if -> { !RUBY_PLATFORM.match?(/mingw/) } do
    gem "chef-ruby-shadow", "~> 3.0.0", platforms: :ruby
  end
end

group(:development, :test) do
  gem "rake", ">= 12.3.3"
  gem "rspec"
  gem "webmock"
  gem "crack", "~> 1.0.1"
  gem "fauxhai-ng" # for chef-utils gem
  # Pinned explicitly rather than floating in via inspec-core, since this is
  # what the lint workflow runs and it also pins our RuboCop version.
  gem "cookstyle", ">= 9.0"
end

instance_eval(ENV["GEMFILE_MOD"]) if ENV["GEMFILE_MOD"]

# If you want to load debugging tools into the bundle exec sandbox,
# add these additional dependencies into Gemfile.local
#
# But doing eval_gemfile("./Gemfile.local") breaks dependabot, so a
# bit of indirection here
local_gemfile = File.join(__dir__, "Gemfile.local")
eval(File.read(local_gemfile)) if File.exist?(local_gemfile)
