
# Gundam Search

1. model

    - search_rows: String or Vec of string
    - search_term: String

2. enums

    - SearchInput(web_sys::HTMLInputElement)

3. functions

    - preview(&mut model: Model, search_term: &str)

        - update model.search_term
        - if model.search_rows then sort and search Toml else search model.search_rows
        - overwrite model.search_rows with the result

    - draw_table(&mut model: Model)

        - format model.search_rows into model.table
        - clear() model.search_term
        - if we are not using search_rows for choosing which colums to display then we can clear() it here too
