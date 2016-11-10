`prose-wc` is intended primarily to be a command-line tool, but can also be used as a library, as demonstrated by [Honeycomb](https://github.com/OpenFurry/honeycomb) (added in [this PR](https://github.com/OpenFurry/honeycomb/pull/71)):

```python
import json
from prose_wc import wc


some_markdown = '''
...
'''

counts = wc.wc(
    None,  # filename not needed
    wc.markdown_to_text(some_markdown))
```