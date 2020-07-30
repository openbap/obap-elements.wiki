This is a high level design for the `obap-data-table` element, which is a "complex" data table. It's difficult to define exactly what a complex data table is, but it should support the following features at a minimum:

### Table Features

* Fixed header.
* Fixed columns.
* Fixed footer.
* Sorting.
* Filtering.
* Grouping.
* Detail Rows.
* Detail pane/view.
* Standard and custom cells.
* Paging and single view.
* Large datasets (horizontal and vertical).
* Flexible cell visualizations (embedded elements).
* Auto, fixed and resizable columns.
* Column reordering.
* User configuration (column visibility, layout persistence).
* Exporting.

### Table Structure

```
data-table
    - grouper
        - group-item
    - table
        - header-row
            - left-fixed-actions
                - fixed-header-action-cell
            - left-fixed-columns
                - fixed-header-cell
            - scrollable-columns
                - scrollable-header-cell
            - right-fixed-columns
                - fixed-header-cell 
            - right-fixed-actions
                - fixed-header-action-cell
        - body-rows
            - left-fixed-actions
                - fixed-body-action-cell
            - left-fixed-columns
                - fixed-body-cell
            - scrollable-columns
                - scrollable-body-cell
            - right-fixed-columns
                - fixed-body-cell 
            - right-fixed-actions
                - fixed-body-action-cell
            - row-detail
        - footer-row
            - left-fixed-actions
                - fixed-footer-action-cell
            - left-fixed-columns
                - fixed-footer-cell
            - scrollable-columns
                - scrollable-footer-cell
            - right-fixed-columns
                - fixed-footer-cell 
            - right-fixed-actions
                - fixed-footer-action-cell
    - footer
        - pager
```

TODO
