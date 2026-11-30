---
title: GroupDocs.Conversion.Options.Convert
second_title: GroupDocs.Conversion for .NET API Reference
description: The namespace provides classes to specify additional options for document conversion process.
type: docs
weight: 130
url: /net/groupdocs.conversion.options.convert/
---

The namespace provides classes to specify additional options for document conversion process.

## Classes

| Class | Description |
| --- | --- |
| [AudioConvertOptions](./audioconvertoptions) | Options for conversion to Audio type. |
| [CadConvertOptions](./cadconvertoptions) | Options for conversion to Cad type. |
| [CommonConvertOptions&lt;TFileType&gt;](./commonconvertoptions-1) | Abstract generic common conversion options class. |
| [CompressionConvertOptions](./compressionconvertoptions) | Options for conversion to Compression file type. |
| [ConvertOptions](./convertoptions) | The general conversion options class. |
| [ConvertOptions&lt;TFileType&gt;](./convertoptions-1) | Abstract generic conversion options class. |
| [DiagramConvertOptions](./diagramconvertoptions) | Options for conversion to Diagram file type. |
| [DocLangConvertOptions](./doclangconvertoptions) | Options for conversion to DocLang file types. |
| [EBookConvertOptions](./ebookconvertoptions) | Options for conversion to EBook file type. |
| [EmailConvertOptions](./emailconvertoptions) | Options for conversion to Email file type. |
| [FinanceConvertOptions](./financeconvertoptions) | Options for conversion to finance type. |
| [Font](./font) | Font settings |
| [FontConvertOptions](./fontconvertoptions) | Options for conversion to Font type. |
| [GisConvertOptions](./gisconvertoptions) | Options for conversion to GIS type. |
| [ImageConvertOptions](./imageconvertoptions) | Options for conversion to Image file type. |
| [ImageFlipModes](./imageflipmodes) | Describes image flip modes. |
| [JpegOptions](./jpegoptions) | Options for conversion to Jpeg file type. |
| [JpgColorModes](./jpgcolormodes) | Describes Jpg color modes enumeration. |
| [JpgCompressionMethods](./jpgcompressionmethods) | Describes Jpg compression modes |
| [MarkdownImageSavingArgs](./markdownimagesavingargs) | Arguments passed to [`ImageSaving`](../groupdocs.conversion.options.convert/imarkdownimagesavingcallback/imagesaving). |
| [MarkdownOptions](./markdownoptions) | Options for conversion to markdown file type. |
| [NoConvertOptions](./noconvertoptions) | Special convert option class, which instructs converter to copy source document without any processing |
| [PageDescriptionLanguageConvertOptions](./pagedescriptionlanguageconvertoptions) | Options for conversion to page descriptions language file type. |
| [PageOrientation](./pageorientation) | Specifies page orientation |
| [PageResizeMode](./pageresizemode) | Specifies how content should be scaled when page size is changed |
| [PdfConvertOptions](./pdfconvertoptions) | Options for conversion to Pdf file type. |
| [PdfDirection](./pdfdirection) | Describes Pdf text direction. |
| [PdfDocumentInfo](./pdfdocumentinfo) | Represents meta information of PDF document. |
| [PdfFontSubsetStrategy](./pdffontsubsetstrategy) | Specifies font subsetting strategy |
| [PdfFormats](./pdfformats) | Describes Pdf formats enumeration. |
| [PdfFormattingOptions](./pdfformattingoptions) | Defines Pdf formatting options. |
| [PdfOptimizationOptions](./pdfoptimizationoptions) | Defines Pdf optimization options. |
| [PdfOptions](./pdfoptions) | Options for conversion to Pdf file type. |
| [PdfPageLayout](./pdfpagelayout) | Describes Pdf page layout. |
| [PdfPageMode](./pdfpagemode) | Describes Pdf page mode |
| [PdfRecognitionMode](./pdfrecognitionmode) | Allows to control how a PDF document is converted into a word processing document. |
| [PresentationConvertOptions](./presentationconvertoptions) | Describes options for conversion to Presentation file type. |
| [ProjectManagementConvertOptions](./projectmanagementconvertoptions) | Options for conversion to Project management file type. |
| [PsdColorModes](./psdcolormodes) | Defines Psd color modes enumeration. |
| [PsdCompressionMethods](./psdcompressionmethods) | Describes Psd compression methods. |
| [PsdOptions](./psdoptions) | Options for converting to Psd file type. |
| [Rotation](./rotation) | Describes page rotation enumeration |
| [RtfOptions](./rtfoptions) | Options for conversion to RTF file type. |
| [SpreadsheetConvertOptions](./spreadsheetconvertoptions) | Options for conversion to Spreadsheet file type. |
| [ThreeDConvertOptions](./threedconvertoptions) | Options for conversion to 3D type. |
| [TiffCompressionMethods](./tiffcompressionmethods) | Describes Tiff compression methods enumeration. |
| [TiffOptions](./tiffoptions) | Options for conversion to TIFF file type. |
| [VideoConvertOptions](./videoconvertoptions) | Options for conversion to Video type. |
| [WatermarkImageOptions](./watermarkimageoptions) | Options for settings watermark to the converted document |
| [WatermarkOptions](./watermarkoptions) | Options for settings watermark to the converted document |
| [WatermarkTextOptions](./watermarktextoptions) | Options for settings text watermark to the converted document |
| [WebConvertOptions](./webconvertoptions) | Options for conversion to Web file type. |
| [WebpOptions](./webpoptions) | Options for conversion to Webp file type. |
| [WordProcessingConvertOptions](./wordprocessingconvertoptions) | Options for conversion to WordProcessing file type. |
## Interfaces

| Interface | Description |
| --- | --- |
| [IConvertOptions](./iconvertoptions) | Represents convert options |
| [IDpiConvertOptions](./idpiconvertoptions) | Represents convert options that support DPI (Dots Per Inch) settings. |
| [IMarkdownImageSavingCallback](./imarkdownimagesavingcallback) | Handles custom processing of images while saving to Markdown. Invoked once per image; mutate [`MarkdownImageSavingArgs`](../groupdocs.conversion.options.convert/markdownimagesavingargs) to control the URI embedded in the Markdown output and/or redirect where the image bytes are written. |
| [IPagedConvertOptions](./ipagedconvertoptions) | Represents convert options that allows conversion to perform page limitation by specifying start page and pages count |
| [IPageRangedConvertOptions](./ipagerangedconvertoptions) | Represents convert options that support conversion of specific list of pages |
| [IPasswordConvertOptions](./ipasswordconvertoptions) | Represents convert options that support password protection for converted documents. |
| [IPdfRecognitionModeOptions](./ipdfrecognitionmodeoptions) | Represents convert options that control recognition mode when converting from PDF |
| [IUsePdfConvertOptions](./iusepdfconvertoptions) | Represents options that support converting to PDF if required |
| [IWatermarkedConvertOptions](./iwatermarkedconvertoptions) | Represents convert options that allow output of conversion to be watermarked |
| [IZoomConvertOptions](./izoomconvertoptions) | Represents convert options that allows conversion to be performed with zoom options |

<!-- DO NOT EDIT: generated by xmldocmd for GroupDocs.Conversion.dll -->
