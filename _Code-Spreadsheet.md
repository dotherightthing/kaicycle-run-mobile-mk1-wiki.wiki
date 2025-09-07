```md
/**
 * @file Code.gs
 * @summary Call library functions via spreadsheet triggers.
 */

/**
 * krmSpreadSheetOnEdit
 *
 * @param {object} e Trigger event object
 */
function krmSpreadSheetOnEdit(e) {
  KaicycleRunMobileMk1.triggerKrmSpreadsheetOnEdit(e);
}

/**
 * krmSpreadSheetOnOpen
 *
 * @param {object} e Trigger event object
 */
function krmSpreadSheetOnOpen(e) {
  KaicycleRunMobileMk1.triggerKrmSpreadsheetOnOpen(e);
}
```
