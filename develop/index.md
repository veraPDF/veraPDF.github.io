---
layout: page
title: Developing with veraPDF
---

This is a quick start guide for developers wanting to work with veraPDF. You'll
need to know a little Java, Maven and git to follow the instructions. We've
assumed you either want to:

- integrate veraPDF into your own Java application; or
- contribute to the veraPDF code base.

Whatever your destination, we'll start the journey together. First you'll need to
decide which version of veraPDF you want to use and how you want to obtain it.

License
-------
VeraPDF free software: you can redistribute it and/or modify it under the terms
of either:

- The [GNU General public license GPLv3+](LICENSE.GPL), see
  - [https://www.gnu.org/licenses/](https://www.gnu.org/licenses/) or
  - [https://www.gnu.org/licenses/gpl-3.0.en.html](https://www.gnu.org/licenses/gpl-3.0.en.html).
- The [Mozilla Public License MPLv2+](LICENSE.MPL), see
  [https://mozilla.org/MPL/2.0/](https://mozilla.org/MPL/2.0/)

Getting veraPDF
---------------

#### Greenfield POM dependency
To include veraPDF's greenfield parser and validation model add:

```xml
<dependency>
  <groupId>org.verapdf</groupId>
  <artifactId>validation-model</artifactId>
  <version>1.30.4</version>
</dependency>
```

You can change the version number if you desire.

### javax vs jakarta
The implementation above depends on javax. If your project uses jakarta, you should use the alternative dependency:

```xml
<dependency>
  <groupId>org.verapdf</groupId>
  <artifactId>validation-model-jakarta</artifactId>
  <version>1.30.4</version>
</dependency>
```

If your project uses `core` or `verapdf-library` dependencies, they also have alternative jakarta versions (`core-jakarta` or `verapdf-library-jakarta` respectively).

### GitHub for source code
The up to date source repos are on GitHub.

#### Greenfield GitHub project
The clone and build the veraPDF consortium's greenfield implementation using git
and Maven:

```shell
git clone https://github.com/veraPDF/veraPDF-validation.git
cd veraPDF-validation
mvn clean install
```

Validating a PDF
----------------
To use the library to validate a PDF file you can do the following:

### Initialising Greenfield Foundry

The veraPDF library needs to be initialised before first use.

```java
import java.io.FileInputStream;
import java.io.IOException;
import java.util.LinkedList;
import java.util.List;

import org.verapdf.core.EncryptedPdfException;
import org.verapdf.core.ModelParsingException;
import org.verapdf.core.ValidationException;
import org.verapdf.gf.foundry.VeraGreenfieldFoundryProvider;
import org.verapdf.pdfa.Foundries;
import org.verapdf.pdfa.PDFAParser;
import org.verapdf.pdfa.results.ValidationResult;
import org.verapdf.pdfa.PDFAValidator;
import org.verapdf.pdfa.flavours.PDFAFlavour;
import org.verapdf.pdfa.flavours.PDFFlavours;

VeraGreenfieldFoundryProvider.initialise();
```

### Validating a PDF File
You only need to initialise once, whichever version you're using, now the code to
validate a file called `mydoc.pdf` against the PDF/A 1b specification is:

```java
PDFAFlavour flavour = PDFAFlavour.fromString("1b");
try (PDFAParser parser = Foundries.defaultInstance().createParser(new FileInputStream("mydoc.pdf"), flavour)) {
    PDFAValidator validator = Foundries.defaultInstance().createValidator(flavour, false);
    ValidationResult result = validator.validate(parser);
    if (result.isCompliant()) {
      // File is a valid PDF/A 1b
    } else {
      // it isn't
    }
} catch (IOException | ValidationException | ModelParsingException | EncryptedPdfException exception) {
	// Exception during validation
}
```

### Automatic flavour detection

If the validation flavour is not known in advance, veraPDF can detect supported
conformance declarations from the document's XMP metadata. A document may claim
conformance to multiple standards (PDF/A, PDF/UA and WTPDF) simultaneously.
Detecting a claim does not establish that the document conforms to that standard.

Use `parser.getFlavours()` to obtain all flavours associated with the parser.
With automatic detection and no fallback flavour, the list may be empty if no
supported conformance claims can be detected, for example when XMP metadata is
missing or cannot be parsed. Check the list before creating a validator.

```java
try (PDFAParser parser = Foundries.defaultInstance()
        .createParser(new FileInputStream("mydoc.pdf"))) {
    List<PDFAFlavour> flavours = parser.getFlavours();
    if (flavours.isEmpty()) {
        // No supported conformance claims could be detected.
        // Select an explicit flavour or skip validation.
    } else {
        PDFAValidator validator = Foundries.defaultInstance().createValidator(flavours);
        List<ValidationResult> results = validator.validateAll(parser);
        for (ValidationResult result : results) {
            System.out.println(result.getPDFAFlavour() + ": "
                    + (result.isCompliant() ? "PASS" : "FAIL"));
        }
    }
} catch (IOException | ValidationException | ModelParsingException | EncryptedPdfException exception) {
    // Exception during validation
}
```

`getFlavour()` returns only the first associated flavour, which is not
necessarily a PDF/A flavour. In veraPDF 1.30.4 it throws
`IndexOutOfBoundsException` if no flavour is available. The fix for
[#1661](https://github.com/veraPDF/veraPDF-library/issues/1661) in the
development branch returns `PDFAFlavour.NO_FLAVOUR` instead.
Prefer `getFlavours()` for compatibility and multiple-flavour validation.
`NO_FLAVOUR` is a sentinel for flavour selection, not a validation profile.

### Specifying a fallback flavour

To perform automatic detection with an explicit fallback, pass
`PDFAFlavour.NO_FLAVOUR` as the requested flavour and a concrete default
flavour as the third argument. For example, to validate against PDF/A-1b
when no supported conformance claim can be detected:

```java
try (PDFAParser parser = Foundries.defaultInstance()
        .createParser(new FileInputStream("mydoc.pdf"),
                PDFAFlavour.NO_FLAVOUR, PDFAFlavour.PDFA_1_B)) {
    PDFAValidator validator = Foundries.defaultInstance()
            .createValidator(parser.getFlavours());
    List<ValidationResult> results = validator.validateAll(parser);
    // Process validation results.
} catch (IOException | ValidationException | ModelParsingException | EncryptedPdfException exception) {
    // Exception during validation
}
```

The fallback is used only when no supported flavour is detected. It is not
used when a particular specification family (such as PDF/A) is absent but
another supported flavour (such as PDF/UA) is detected. In general,
`getFlavours()` returns the flavours currently associated with the parser,
which may be explicitly selected, automatically detected or supplied as a
fallback; they need not all be declarations found in the document.

### Selecting specification families

To validate only against selected specification families, filter the detected
flavours before creating the validator. The following example selects PDF/A
and PDF/UA, excluding WTPDF:

```java
try (PDFAParser parser = Foundries.defaultInstance()
        .createParser(new FileInputStream("mydoc.pdf"))) {
    List<PDFAFlavour> detectedFlavours = parser.getFlavours();
    List<PDFAFlavour> flavours = new LinkedList<>();
    for (PDFAFlavour flavour : detectedFlavours) {
        if (PDFFlavours.isFlavourFamily(flavour, PDFAFlavour.SpecificationFamily.PDF_A) ||
                PDFFlavours.isFlavourFamily(flavour, PDFAFlavour.SpecificationFamily.PDF_UA)) {
            flavours.add(flavour);
        }
    }
    if (flavours.isEmpty()) {
        // No detected flavour belongs to the selected families.
    } else {
        PDFAValidator validator = Foundries.defaultInstance().createValidator(flavours);
        List<ValidationResult> results = validator.validateAll(parser);
        for (ValidationResult result : results) {
            System.out.println(result.getPDFAFlavour() + ": "
                    + (result.isCompliant() ? "PASS" : "FAIL"));
        }
    }
} catch (IOException | ValidationException | ModelParsingException | EncryptedPdfException exception) {
    // Exception during validation
}
```

The veraPDF Processor
---------------------
There's a higher level processor API aimed at developers wanting to combine the
low-level components. You can read more in on the [processor page](processor).
