### Positive

- Learned how to create python web services, this is extremely useful since python can be used to prototype ideas very quickly because the language is simple (Compared to, for example java)
- VirtualEnv seems like a very useful tool for development.
- It was fun combining previous knowledge with new things

### Other

I ran into some odd bugs because of using slightly different approach than the ones given in the course material.

For example when a custom login_required method was implemented, it was incompatible with the method in flask_login:

When flask_login uses `@login_required`, the new method required to use `@login_required()` for to get default role variable. This was likely due to the usage of Flask Blueprints for splitting the app into multiple files.
If the parentheses were not used, flask would attempt to register routes with the name of the method returned by `login_required` method, `wrapper` (For example `area.wrapper`) - which caused the app to not run.
