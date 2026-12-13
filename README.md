# SurfacePHP SyntaxHighlight

Native syntax highlighting for code blocks. Install `surfacephp/syntax-highlight` from a private Composer repository
and rebuild your native app. The package selects the NSH `highlight`
feature through Composer metadata. It requires a feature-aware SurfacePHP SDK.

```php
use Surface\SyntaxHighlight\SyntaxHighlight;

SyntaxHighlight::code('snippet', 'echo 42;', 'php');
```

The code is displayed as text, never executed. Unknown languages fall back to plain text.

Use the returned node in your SurfacePHP component tree.
