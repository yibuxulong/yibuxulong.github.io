source "https://rubygems.org"

# The Command Line Tools linker on macOS 27 cannot read that SDK
# (unknown architecture arm64e.x1). Point gem builds at an older SDK.
begin
  probe = "/tmp/jekyll-sdk-check.c"
  File.write(probe, "int main(void){return 0;}\n")
  linked = system("clang", "-o", "/tmp/jekyll-sdk-check", probe, out: File::NULL, err: File::NULL)
  unless linked
    fallback = Dir["/Library/Developer/CommandLineTools/SDKs/MacOSX*.sdk"]
      .select { |path| File.directory?(path) && !File.realpath(path).include?("MacOSX27") }
      .max
    ENV["SDKROOT"] = fallback if fallback
  end
rescue StandardError
  nil
end

# Hello! This is where you manage which Jekyll version is used to run.
# When you want to use a different version, change it below, save the
# file and run `bundle install`. Run Jekyll with `bundle exec`, like so:
#
#     bundle exec jekyll serve
#
# This will help ensure the proper Jekyll version is running.
# Happy Jekylling!
# gem "jekyll", "~> 3.8.5"

# This is the default theme for new Jekyll sites. You may change this to anything you like.
gem "minima", "~> 2.0"

# If you want to use GitHub Pages, remove the "gem "jekyll"" above and
# uncomment the line below. To upgrade, run `bundle update github-pages`.
gem "github-pages", group: :jekyll_plugins

gem "webrick", "~> 1.8"
