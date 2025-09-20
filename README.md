# News Article Text Analyzer

A comprehensive Python tool for analyzing news articles and extracting valuable text insights.

## Features

This program provides the following text analysis capabilities:

1. **Word Counting**: Count the number of times a specific word appears in the text
2. **Most Common Word**: Identify the most frequently used word (with stop word filtering)
3. **Average Word Length**: Calculate the average length of words in the text
4. **Paragraph Counting**: Count the number of paragraphs in the article
5. **Sentence Counting**: Count the number of sentences with proper punctuation handling

## Installation

No external dependencies required! The program uses only Python standard library modules:
- `re` (regular expressions)
- `collections.Counter` (frequency counting)
- `typing` (type hints)

## Usage

### Basic Usage

```python
from pythonAssessment import NewsAnalyzer

# Initialize with your news article text
article_text = "Your news article content here..."
analyzer = NewsAnalyzer(article_text)

# Use the analysis methods
word_count = analyzer.count_word("technology")
most_common = analyzer.get_most_common_word()
avg_length = analyzer.get_average_word_length()
paragraphs = analyzer.count_paragraphs()
sentences = analyzer.count_sentences()
```

### Running the Demo

To see the analyzer in action with a sample news article:

```bash
python3 pythonAssessment.py
```

## API Reference

### `NewsAnalyzer(text: str)`

Initialize the analyzer with news article text.

#### Methods

**`count_word(word: str) -> int`**
- Count occurrences of a specific word (case-insensitive)
- Handles punctuation automatically
- Returns: Integer count of word occurrences

**`get_most_common_word(exclude_stop_words: bool = True) -> Tuple[str, int]`**
- Find the most frequently used word
- Option to exclude common stop words (the, a, an, etc.)
- Returns: Tuple of (word, count)

**`get_average_word_length() -> float`**
- Calculate average word length excluding punctuation
- Returns: Float rounded to 2 decimal places

**`count_paragraphs() -> int`**
- Count paragraphs separated by double newlines
- Filters out empty paragraphs
- Returns: Integer paragraph count

**`count_sentences() -> int`**
- Count sentences ending with . ! or ?
- Handles common abbreviations (Mr., Dr., etc.)
- Returns: Integer sentence count

**`get_word_frequency_distribution(top_n: int = 10) -> Dict[str, int]`**
- Get frequency distribution of most common words
- Excludes stop words by default
- Returns: Dictionary of {word: frequency}

**`get_text_statistics() -> Dict[str, any]`**
- Get comprehensive text statistics
- Returns: Dictionary with multiple metrics

## Example Output

```
=== NEWS ARTICLE ANALYSIS ===

1. WORD COUNTING EXAMPLES:
   'technology' appears 3 time(s)
   'business' appears 2 time(s)
   'companies' appears 2 time(s)

2. MOST COMMON WORD (excluding stop words):
   Most common word: 'technology' (3 occurrences)

3. AVERAGE WORD LENGTH:
   Average word length: 6.26 characters

4. PARAGRAPH COUNT:
   Number of paragraphs: 6

5. SENTENCE COUNT:
   Number of sentences: 13

6. COMPREHENSIVE STATISTICS:
   Total words: 190
   Unique words: 136
   Characters (with spaces): 1460
   Characters (without spaces): 1229
```

## Features in Detail

### Word Counting
- Case-insensitive matching
- Automatic punctuation removal
- Handles hyphenated words and contractions

### Most Common Word Detection
- Configurable stop word filtering
- Handles ties by returning the first occurrence
- Comprehensive stop word list included

### Average Word Length
- Excludes punctuation from calculations
- Returns precise decimal values
- Handles empty text gracefully

### Paragraph Counting
- Identifies paragraphs by double newlines
- Filters out whitespace-only paragraphs
- Works with various paragraph formatting styles

### Sentence Counting
- Recognizes multiple sentence endings (. ! ?)
- Handles common abbreviations properly
- Avoids false positives from decimal numbers

## Technical Implementation

- **Regular Expressions**: Used for text parsing and pattern matching
- **Counter Class**: Efficient frequency counting from collections module
- **Type Hints**: Full type annotation for better code documentation
- **Error Handling**: Graceful handling of edge cases (empty text, etc.)
- **Stop Words**: Curated list of common English stop words

## Customization

You can easily customize the analyzer by:

1. **Adding Stop Words**: Modify the `stop_words` set in the constructor
2. **Changing Abbreviations**: Update the abbreviations list in `count_sentences()`
3. **Adjusting Word Extraction**: Modify the regex pattern in `_extract_words()`

## Use Cases

This tool is perfect for:

- **Content Analysis**: Analyzing news articles, blog posts, and documents
- **Writing Assessment**: Evaluating text complexity and readability
- **Data Journalism**: Extracting insights from large text corpora
- **Academic Research**: Text analysis for research projects
- **SEO Analysis**: Keyword frequency and content optimization

## License

This project is open source and available for educational and commercial use.