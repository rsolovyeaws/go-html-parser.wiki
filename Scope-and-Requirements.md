1. **HTML Parsing Goals:**
   - Handle malformed HTML gracefully.
   - Focus only on visible content and structure.
   - Differentiate between void and regular elements.
   - Decode entities (e.g., `&nbsp;`, `&amp;`).

2. **Tree Representation:**
   - Represent nodes with tag name, attributes, content, and optional metadata (e.g., position).
   - Ignore standalone whitespace nodes.
   - Include parent pointers for flexible traversal.

3. **Navigation and Queries:**
   - Implement simple query methods (`FindByTag`, `FindByID`, `FindByClass`).
   - Add DOM-style traversal (`parent`, `child`, `sibling`) and a high-level search API.

4. **Data Extraction:**
   - Provide helper methods for extracting attributes and text content.

5. **Extensibility:**
   - Focus on HTML parsing only; defer XML or custom tag handling for later.
   - Keep the parser simple and avoid plugins/hooks.

6. **Performance:**
   - Parsing the entire document into memory is acceptable.