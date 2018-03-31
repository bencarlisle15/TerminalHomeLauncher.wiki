Introduced in t-ui beta 6.5.5.

This feature let's you **extract** text from **HTML** pages and display it inside t-ui.

## XPath
**XPath** is a language used to find particular nodes and tags in HTML/XML documents. It's very easy to understand, and very powerful.

- **Tutorial**: [**w3schools**](https://www.w3schools.com/xml/xpath_intro.asp)<br>
- **Examples**: [**w3schools**](https://www.w3schools.com/xml/xpath_examples.asp)<br>
- **Tester**: [**freeformatter.com**](https://www.freeformatter.com/xpath-tester.html)

## Format
Values:

- `%n` -> newline
- `%t` -> tag name (of the matched nodes)
- `%t(attributeName)` -> the value of the attribute `attributeName` of the matched node
- `%v` -> the value of the matched nodes
- `%a(format)(separator)` -> prints every attribute of the matched nodes
   * `%an` -> attribute name
   * `%av` -> attribute value