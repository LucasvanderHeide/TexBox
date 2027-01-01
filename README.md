# TexBox

**A toolbox for text utilities in R**

TexBox is a small R package containing useful functions for working with text. It was developed as part of the HU Workflows course.

The package brings together several simple text utilities that can help users analyse and clean text, for example when writing reports or working with word and character limits.

## Features

TexBox currently contains four functions:

| Function | Description |
|---|---|
| `word_count()` | Counts the number of words in text. |
| `sentence_count()` | Counts the number of sentences in text. |
| `clean_text()` | Removes unnecessary whitespace. |
| `text_summary()` | Combines text statistics into one overview. |

### `word_count()`

Counts the number of words in a character vector. Whitespace is used to separate words.

```r
word_count("Hello world!")
# Returns: 2
```

### `sentence_count()`

Counts sentences using periods, exclamation marks and question marks as sentence separators.

```r
sentence_count("Hello! How are you? I am fine.")
# Returns: 3
```

### `clean_text()`

Cleans text by replacing repeated whitespace, tabs and line breaks with single spaces and removing whitespace at the beginning and end.

```r
clean_text("  Hello    world!  ")
# Returns: "Hello world!"
```

### `text_summary()`

Combines several text statistics into a data frame containing the original text, character count, word count and sentence count.

```r
text_summary("Hello world!")
```

## Installation

You can install TexBox directly from GitHub using `devtools`:

```r
install.packages("devtools")

devtools::install_github(
  "lucasvanderheide/TexBox",
  build_vignettes = TRUE
)
```

Load the package:

```r
library(TexBox)
```

## Example usage

```r
library(TexBox)

# Count words
word_count("Hello from TexBox!")

# Count sentences
sentence_count("This is TexBox. It works!")

# Clean text
clean_text("  Welcome    to TexBox!  ")

# Generate a text summary
text_summary("Hello world! Welcome to TexBox.")
```

## Package structure

The package follows the standard R package structure:

- `R/` – Contains the four function scripts.
- `man/` – Contains the generated function documentation.
- `vignettes/` – Contains the package user guide.
- `DESCRIPTION` – Contains package metadata and dependencies.
- `NAMESPACE` – Defines the exported functions.
- `LICENSE` and `LICENSE.md` – Contain the MIT License.

## Documentation

TexBox uses **roxygen2** for function documentation. The documentation is written directly above each function and includes descriptions, parameters, return values and examples.

The package also includes a vignette called *A Quickstart with TexBox*, which introduces the package and demonstrates how to use its functions.

After installation, the vignette can be opened with:

```r
vignette("texbox", package = "TexBox")
```

## Testing and validation

The functions were tested individually with different types of input, including:

- Multiple text elements.
- Empty strings.
- Missing values.
- Extra whitespace.
- Invalid input.

During development, `devtools::load_all()` was used to load the development version of the package, while `devtools::document()` generated the documentation.

The package was also checked using:

```r
devtools::check()
```

The final package check completed with:

- 0 errors
- 0 warnings
- 0 notes

The package was also installed from GitHub and tested outside its original development workflow.

## Limitations and future improvements

TexBox is intentionally a small collection of text utilities. Some limitations remain.

For example, `sentence_count()` uses punctuation marks to identify sentence boundaries. This means abbreviations such as "Dr." can incorrectly be interpreted as the end of a sentence.

Possible future improvements include:

- More accurate sentence detection.
- Additional text statistics.
- Character-specific counting.
- Text formatting utilities, such as Markdown formatting.

## License

TexBox is released under the MIT License. See [LICENSE](LICENSE) for details.

## Author

**Lucas van der Heide**

Developed as part of the HU Workflows course.

GitHub repository: [LucasvanderHeide/TexBox](https://github.com/LucasvanderHeide/TexBox)
