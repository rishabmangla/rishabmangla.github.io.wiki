[FZF](https://github.com/junegunn/fzf) is the Fuzzy Finder.  A fast curses based CLI for searching a list of inputs.

It's very useful for navigating and scripting workflows with large amounts of inputs like our code repositories.

==Installation on your Dev Box ==

{{NOTICE|msg=You'll need to use the http internet proxy to reach the code repositories for this open source project.}}

1.  Clone the Source Repo (it's not available in CentOS yet)

<code lang="sh">
git -c http.proxy=fwdproxy:8080 clone --depth 1 https://github.com/junegunn/fzf.git ~/.fzf
</code>

2. Run the install script

<code lang="sh">
env $(fwdproxy-config --format=sh curl) ~/.fzf/install
</code>

If you enable key bindings, you have a few keyboard shortcuts in your shell:

*  CTRL-R - Fuzzy search your shell history and run the selected command
* CTRL-T - Fuzzy search the current directory and echo the selected filename

If you enable fuzzy completion, you can type <tt>**<TAB></tt> and fzf will spawn to complete the term, for example:

<code lang="sh">
vim ~/www/**<TAB>
</code>

== Using ==

FZF is great for shell workflows.  Some examples:

<code lang="sh">
# Edit a file in VIM
vim $(fzf)
# Find a json file and pretty print
fzf -q '.json$ ' | xargs jq .
</code>