Once you start having many different branches of your repo, you will want to avoid getting confused about which branch you are currently working on. One way to do that is to make your terminal "git aware", by entering the following lines in your bashrc:

  # Set the prompt to show the current git branch:
  function parse_git_branch {
    ref=$(git symbolic-ref HEAD 2> /dev/null) || return
    echo "("${ref#refs/heads/}")" 
  }
  PS1="\h:\W$RED \$(parse_git_branch)$NO_COLOR $"
