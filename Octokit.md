    <!doctype html>
    <html>
        <head>
            <title>Git Repo API</title>
        </head>
        <body>
        <script type="module">
            import { Octokit } from "https://cdn.skypack.dev/@octokit/core";

            const octokit = new Octokit({
                auth: "foo"
            });
            
            async function foo(){ 
                const { data } = await octokit.request("/user");

                console.log("data:" + JSON.stringify(data))
            }

            /*
            To get the file sha, change this URL:
                https://github.com/octokit/core.js/blob/master/README.md
            to this:
                https://api.github.com/repos/octokit/core.js/contents/README.md
            the pattern is:
                https://api.github.com/repos/[owner]/[reponame]/contents/[filepath]

            And read the sha value from the JSON response
            */

            async function bar(){
                const { data } = await octokit.request('/repos/{owner}/{repo}/git/blobs/{file_sha}', {
                owner: 'sweattep',
                repo: 'ancient_quotes',
                file_sha: '8807254f4e989c1d5874d0b3e7c953703c7e85cd'
                })                
                if (data?.content) {
                    console.log("Blob data:" + data?.content)
                    console.log("Decoded Blob data:" + atob(data?.content))
                }
                else {
                    console.log("Blob GET response has no content node")
                }
            }
            foo()
            bar()
        </script>
    </body>
    </html>
