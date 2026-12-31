# frozen_string_literal: true

# ==============================================================================
# Helpers
# ==============================================================================

# Returns added lines of a patch as pairs of [line number in the new file, text]
def added_lines(patch)
  line_number = nil

  patch.each_line.with_object([]) do |line, result|
    if (hunk = line.match(/^@@ -\d+(?:,\d+)? \+(\d+)/))
      line_number = hunk[1].to_i
    elsif line_number.nil? || line.start_with?('-', '\\')
      next
    else
      result << [line_number, line[1..-1].chomp] if line.start_with?('+')
      line_number += 1
    end
  end
end

# Returns the text of removed lines of a patch
def removed_lines(patch)
  in_hunk = false

  patch.each_line.with_object([]) do |line, result|
    in_hunk = true if line.start_with?('@@ ')
    result << line[1..-1].chomp if in_hunk && line.start_with?('-')
  end
end

# Drops comments and the contents of string literals from a line of Swift code
def strip_comments_and_strings(line)
  return '' if line =~ /^\s*\*/

  line
    .gsub(/"(?:\\.|[^"\\])*"/, '""')
    .gsub(%r{/\*.*?\*/}, '')
    .sub(%r{//.*$}, '')
    .sub(%r{/\*.*$}, '')
end

# Checks for `value!`. Skips `!=`, `try!`, `as!` and implicitly unwrapped types such as `UILabel!`
def force_unwrapping?(code)
  code
    .gsub(/\b(?:try|as)!/, '')
    .gsub(/(?::|->)\s*\[?[A-Z]\w*(?:\.[A-Z]\w*)*(?:<[^>]*>)?\]?!/, '')
    .match?(/[\w)\]}"]!(?!=)/)
end

# Extracts package locations from `.package(...)` declarations
def package_dependencies(lines)
  lines
    .join("\n")
    .scan(/\.package\(\s*(?:name:\s*"[^"]*",\s*)?(?:url|path|id):\s*"([^"]+)"/)
    .flatten
end

# ==============================================================================
# General PR checks
# ==============================================================================

# Encourage smaller PRs
if git.lines_of_code > 1000
  warn('Very large PR - review may take longer, consider breaking it into smaller chunks')
elsif git.lines_of_code > 500
  warn('Big PR - consider breaking it into smaller chunks')
end

# Check PR has a description
# if github.pr_body.length < 10
#   fail('Please provide a meaningful PR description')
# end

# Check PR title follows conventional commits
unless github.pr_title =~ /^(feat|fix|docs|style|refactor|test|chore|perf|ci|build|revert)(\(.+\))?!?:/
  warn('PR title should follow Conventional Commits format (e.g., `feat: add new feature`)')
end

# ==============================================================================
# File checks
# ==============================================================================

changed_files = git.modified_files + git.added_files
changed_swift_files = changed_files.grep(/\.swift$/)

has_test_changes = changed_files.any? { |path| path =~ %r{^Tests/.*\.swift$} }
has_app_changes = changed_files.any? { |path| path =~ %r{^Sources/} }

# Package.swift and version-specific manifests, e.g. Package@swift-6.0.swift
modified_manifests = git.modified_files.grep(/\APackage(@swift-[\d.]+)?\.swift\z/)
has_readme_changes = changed_files.include?('README.md')
has_docs_changes   = changed_files.grep(/\.md$/).any?

# ==============================================================================
# Tests
# ==============================================================================

# Non-trivial amounts of app changes without tests
if git.lines_of_code > 50 && has_app_changes && !has_test_changes
  warn('This PR may need tests. Consider adding test coverage.')
end

# Encourage test coverage for new files
added_swift_files = git.added_files.grep(/Sources\/.*\.swift$/)
if added_swift_files.any? && !has_test_changes
  warn("New Swift files added but no tests. Consider adding tests for: #{added_swift_files.join(', ')}")
end

# ==============================================================================
# Test file verification with project structure check
# ==============================================================================

# Helper function to check if a file exists in the project
def file_exists_in_project?(filepath)
  File.exist?(filepath)
end

# All added/modified source files
source_files = changed_files
                 .grep(%r{^Sources/.*\.swift$})
                 .reject { |path| File.basename(path) =~ /\+/ }

# All added/modified test files inside Tests/
test_filenames = changed_files
                   .grep(%r{^Tests/.*\.swift$})
                   .map { |p| File.basename(p) }
                   .to_set

missing_tests = []
missing_test_files = []

source_files.each do |path|
  filename = File.basename(path, ".swift")
  
  # Skip protocols, e.g. IValidator (but not ImageView)
  next if filename =~ /^I[A-Z]/
  
  expected_test_file = "#{filename}Tests.swift"

  unless test_filenames.include?(expected_test_file)
    possible_test_paths = [
      "Tests/#{expected_test_file}",
      "Tests/**/#{expected_test_file}",
      "**/Tests/**/#{expected_test_file}"
    ]
    
    test_file_exists = possible_test_paths.any? do |pattern|
      !Dir.glob(pattern).empty?
    end
    
    if test_file_exists
      missing_tests << { 
        file: filename, 
        expected: expected_test_file,
        exists: true
      }
    else
      missing_test_files << { 
        file: filename, 
        expected: expected_test_file,
        exists: false
      }
    end
  end
end

# Report missing tests (file exists but not updated)
if missing_tests.any?
  list = missing_tests
           .map { |m| "- `#{m[:file]}` → test file exists: `#{m[:expected]}` (consider updating if logic changed)" }
           .join("\n")

  message("ℹ️ Some source files have tests that weren't updated:\n#{list}")
end

# Report missing test files (file doesn't exist in project)
if missing_test_files.any?
  list = missing_test_files
           .map { |m| "- `#{m[:file]}` → expected test file: `#{m[:expected]}`" }
           .join("\n")

  warn("⚠️ Some source files are missing corresponding test files:\n#{list}")
end

# ==============================================================================
# Package.swift changes
# ==============================================================================

if modified_manifests.any?
  message("📦 #{modified_manifests.join(', ')} modified - please ensure:")
  message('- Dependencies are pinned to specific versions')
  message('- New dependencies are documented in README')
  message('- Platform requirements are correct')
  
  # Check if README was updated when adding dependencies
  has_new_dependencies = modified_manifests.any? do |file|
    patch = git.diff_for_file(file).patch
    (package_dependencies(added_lines(patch).map(&:last)) - package_dependencies(removed_lines(patch))).any?
  end

  if has_new_dependencies && !has_readme_changes
    warn('New dependency added but README not updated')
  end
end

# ==============================================================================
# Documentation
# ==============================================================================

# Check if public API changes include documentation updates
public_api_changes = git.diff.select do |file|
  next unless file.path =~ %r{^Sources/.*\.swift$}

  (added_lines(file.patch).map(&:last) + removed_lines(file.patch)).any? do |line|
    strip_comments_and_strings(line) =~ /\b(?:public|open)\s+[a-z@]/
  end
end

if public_api_changes.any? && !has_docs_changes
  warn('Public API changed but no documentation updates found')
end

# ==============================================================================
# Code quality
# ==============================================================================

changed_swift_files.each do |file|
  diff = git.diff_for_file(file)
  next unless diff

  added_lines(diff.patch).each do |line_number, line|
    code = strip_comments_and_strings(line)

    # Check for TODO/FIXME comments
    if line.include?('TODO') || line.include?('FIXME')
      warn("#{file}:#{line_number} contains TODO/FIXME - create an issue for tracking", file: file, line: line_number)
    end

    # Check for print statements (should use proper logging)
    if code =~ /\bprint\s*\(/
      warn("#{file}:#{line_number} contains print() statement - consider using proper logging", file: file, line: line_number)
    end

    # Check for force unwrapping
    if force_unwrapping?(code)
      warn("#{file}:#{line_number} contains force unwrapping (!) - consider using safe unwrapping", file: file, line: line_number)
    end
  end
end

# ==============================================================================
# Generated files
# ==============================================================================

generated_files = git.modified_files.grep(/Generated/)
if generated_files.any?
  message("⚠️ Generated files were modified: #{generated_files.join(', ')}")
  message('Please verify these changes are intentional')
end

# ==============================================================================
# Success message
# ==============================================================================

if status_report[:errors].empty? && status_report[:warnings].empty?
  message('✅ Great job! All checks passed.')
end
