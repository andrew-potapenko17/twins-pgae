Prerequisites

Jinja2

Instructions to Run

pipx run jinja-cli -d context.json index.j2 > index.html

open index.html

Commentary on the Work

I also worked on the JavaScript part of the project, where the frontend can directly take a string date for new updates and handle it properly, without needing the backend to preprocess it.

I had an idea to pass a dictionary called matches and then process it with JavaScript, but there wasn’t enough time to implement it properly.

Logical Conclusions in Code:
- If a twin doesn’t have favorites, likes, or dislikes, we simply don’t render it (as shown in the Figma design).
- If we have 3 or fewer twins, there’s no need to render the "Show More" button, as it becomes unnecessary. Otherwise, we render the first 3, and the "Show More" button appears.