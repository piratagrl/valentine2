function doGet(e) {
  // Automatically locks after the last day of February 2028 (leap year: Feb 29, 2028)
  var today = Utilities.formatDate(
    new Date(),
    Session.getScriptTimeZone(),
    'yyyy-MM-dd'
  );
  var forcePreview = e && e.parameter && e.parameter.preview === 'construction';

  if (forcePreview || today > '2028-02-29') {
    return HtmlService.createHtmlOutputFromFile('construction')
      .setTitle('Case Closed · Welcome to the New Season!')
      .setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL)
      .addMetaTag('viewport', 'width=device-width, initial-scale=1');
  }

  return HtmlService.createHtmlOutputFromFile('index')
    .setTitle('Nocturne Files: The Crimson Parlor')
    .setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL)
    .addMetaTag('viewport', 'width=device-width, initial-scale=1');
}
