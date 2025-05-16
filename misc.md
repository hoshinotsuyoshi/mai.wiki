misc

-------

## summary

usage(dsl):

```ruby
# ~/.config/mai/tasks/summarize_article/main.rb

Class.new(Mai) do
  # Defines the prompt sent to the Gemini API.
  # 'input' contains the text read from stdin.
  def text(input)
    "Summarize the following article concisely:\n\n#{input}"
  end

  # def response_schema
  #   { "type": "STRING" }
  # end

  # def model
  #   "gemini-2.0-flash"
  # end
end
```

usage(calling):

```console
#!/bin/bash -euo pipefail

git diff HEAD~2 HEAD | \
  mai run summarize_pr | \
  mai run translate | \
  jq -r .main
```

usage(calling):

```console
#!/bin/bash -euo pipefail

mai run task1 --no-stdin | \
  mai run task2 | \
  jq -r .main
```



## tsuyomi

### mruby

- It's fun!
- portable!
- linux or macOS
    - almost one binary


## tsurami

### mruby

- no HTTP(S) client
   - community library is too old. 
   - I call `curl` !
- no RegExp
   - community library is too old. 
- no Dir.glob
- <del>no `JSON` </del>
- <del>no `ENV` </del>
- <del>no `Tempfile` </del>