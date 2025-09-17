-v means verbose.

git remote → shows just the remote names (e.g., origin).

git remote -v → shows the URLs for each remote, split into (fetch) and (push):

origin  https://github.com/ofosubernard2/private-repo.git (fetch)
origin  https://github.com/ofosubernard2/private-repo.git (push)


You can have different URLs for fetching vs pushing (e.g., read-only fetch URL and authenticated push URL).

Handy commands:

git remote show origin                 # detailed info incl. HEAD branch
git remote get-url --all origin        # print fetch/push URLs
git remote set-url origin <url>        # set fetch (and push if no pushURL)
git remote set-url --push origin <url> # set a distinct push URL


So in your output, both fetch and push use the same HTTPS URL for origin.