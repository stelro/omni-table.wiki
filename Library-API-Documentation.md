This documentation provides an overview of the available classes and their APIs to help you create, format, and render ASCII grid tables in your C++ projects.

---

## Table Class

The `Table` class (in the `gctable` namespace) is the core component for building and rendering grid tables.

### Public Methods

#### `Row &operator[](size_t index);`
- **Usage:**  
  Access (or modify) the row at the given zero-based index.
- **Parameters:**  
  - `index`: A `size_t` value representing the row to access.
- **Returns:**  
  A reference to the `Row` object.

#### `const Row &operator[](size_t index) const;`
- **Usage:**  
  Access a constant row at the specified index (read-only).
- **Parameters:**  
  - `index`: A `size_t` value representing the row to access.
- **Returns:**  
  A constant reference to the `Row` object.

#### `void add_row(const Row &row);`
- **Usage:**  
  Append a new row to the table.
- **Parameters:**  
  - `row`: A `Row` object containing the data for the new row.

#### `void print();`
- **Usage:**  
  Render and print the complete table to the console with the applied styles, alignments, and borders.
- **Parameters:**  
  None.

#### `void set_alignment(Alignment alignment) noexcept;`
- **Usage:**  
  Set the default alignment for cell content.
- **Parameters:**  
  - `alignment`: An `Alignment` enum value (e.g., `Alignment::center`, `Alignment::left`, or `Alignment::right`).

#### `void set_border_style(BorderStyle border_style) noexcept;`
- **Usage:**  
  Configure the style of the table borders using a combination of `BorderStyle` enum flags.
- **Parameters:**  
  - `border_style`: A `BorderStyle` value (or a bitwise combination, e.g., `BorderStyle::full | BorderStyle::header`).

#### `void set_max_column_width(std::size_t width) noexcept;`
- **Usage:**  
  Set a fixed maximum width for each column.
- **Parameters:**  
  - `width`: A `std::size_t` value representing the maximum width.  
    A value of `0` means there is no limit (cells will expand to the width of the widest content).

#### `void set_border_chars(const std::string &vertical, const std::string &horizontal, const std::string &intersection);`
- **Usage:**  
  Customize the characters used for vertical borders, horizontal lines, and intersections.
- **Parameters:**  
  - `vertical`: A string for vertical borders.
  - `horizontal`: A string for horizontal lines.
  - `intersection`: A string for border intersections.

#### `void enable_border_style(format::style style);`
- **Usage:**  
  Enable ANSI color and text modifiers for the table borders.
- **Parameters:**  
  - `style`: A `format::style` value that specifies the desired border style.

#### `void enable_vertical_centering(bool enabled) noexcept;`
- **Usage:**  
  Enable or disable vertical centering for cell content.
- **Parameters:**  
  - `enabled`: A boolean value; set to `true` to enable vertical centering.


## Cell Class

The `Cell` class represents an individual cell in the table and supports custom formatting and border options.

### Constructors

- **`Cell();`**  
  Default constructor.

- **`Cell(const std::string &c);`**  
  Constructs a cell from a `std::string`.

- **`Cell(std::string_view c);`**  
  Constructs a cell from a `std::string_view`.

- **`Cell(const char *c);`**  
  Constructs a cell from a C-string.

- **`Cell(int c);`**  
  Constructs a cell from an integer (converted to a string).

- **`Cell(float c);`** and **`Cell(double c);`**  
  Constructs a cell from a floating-point value (converted to a string).

### Public Methods

#### `void set_cell_style(format::style style);`
- **Usage:**  
  Set the ANSI style for this cell.
- **Parameters:**  
  - `style`: A `format::style` value.
- **Remarks:**  
  Marks the cell’s style as set and updates the internal formatter.

#### `void set_skip_border(bool flag);`
- **Usage:**  
  Enable or disable the border for this cell.
- **Parameters:**  
  - `flag`: A boolean value; `true` to skip drawing the border for this cell.

#### `bool skip_border() const;`
- **Usage:**  
  Check whether the border is skipped for this cell.
- **Returns:**  
  `true` if the border is disabled, otherwise `false`.

#### `const std::string &get_content() const;`
- **Usage:**  
  Retrieve the content of the cell.

#### `bool is_formatter_set() const;`
- **Usage:**  
  Determine if a style formatter has been set for the cell.

#### `format::Formatter get_formatter() const;`
- **Usage:**  
  Retrieve the cell’s formatter for ANSI styles.

#### `const CellFormat &get_cell_format() const;`
- **Usage:**  
  Access the complete cell format structure, which includes the formatter and the border-skip flag.

---

## Formatter Class & Formatting Styles

The `Formatter` class (in the `gctable::format` namespace) manages ANSI styles for text formatting, while the `style` enum defines the supported styles and colors.

### `format::style` Enum

Supported style options include:

- **Text Styles:**
  - `none`
  - `bold`
  - `faint`
  - `italic`
  - `underline`

- **Colors:**
  - `black`
  - `red`
  - `green`
  - `yellow`
  - `blue`
  - `magenta`
  - `cyan`
  - `white`

*Note:* Bitwise operators (`|` and `&`) are overloaded to allow combination of styles.

### Formatter Class

#### `void add_style(style s);`
- **Usage:**  
  Add a style flag to the formatter.
- **Parameters:**  
  - `s`: A `style` enum value.
- **Remarks:**  
  Updates the internal style flags and recomputes the ANSI prefix for the style.

#### `auto get_style_prefix() const;`
- **Usage:**  
  Retrieve the computed ANSI style prefix to be prefixed to styled text.

#### `auto get_style_suffix() const;`
- **Usage:**  
  Retrieve the ANSI style suffix (typically used to reset the style).

---

## Row Class

The `Row` class (in the `omni` namespace) represents a row of cells within a table and provides functionality to manipulate row-level styling and cell merging.

### Constructors

- **`Row();`**  
  Default constructor.

- **`Row(std::initializer_list<Cell> cells);`**  
  **Usage:** Construct a row with an initializer list of cells.

### Public Methods

#### `Cell &operator[](std::size_t index);`
- **Usage:**  
  Access (or modify) the cell at the given zero-based index within the row.
- **Remarks:**  
  The row automatically resizes if the provided index is out of range.

#### `const std::vector<Cell> &get_cells() const;`
- **Usage:**  
  Retrieve a constant reference to the vector of cells in the row.

#### `std::vector<Cell> &get_cells();`
- **Usage:**  
  Retrieve a modifiable reference to the vector of cells.

#### `void set_row_style(format::style style);`
- **Usage:**  
  Apply a style to the entire row by adding the style flag to the row’s formatter.
- **Parameters:**  
  - `style`: A `format::style` value.

#### `void merge_and_center(std::size_t start_pos, std::size_t end_pos);`
- **Usage:**  
  Merge cells in the row from `start_pos` to `end_pos` (inclusive) and center the combined content.
- **Parameters:**  
  - `start_pos`: The starting cell index for the merge.
  - `end_pos`: The ending cell index for the merge.
- **Remarks:**  
  This supports more complex table layouts. *(Additional merging functionalities are noted as TODOs.)*

#### `const auto &get_formatter() const;`
- **Usage:**  
  Retrieve the row’s formatter to access the applied styles.

---

This documentation provides an overview of the key APIs and usage guidelines for the omni-table library. For further examples and advanced usage, please refer to the repository’s sample code and additional documentation.
