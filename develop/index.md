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
  <version>${verapdf.version}</version>
</dependency>
```

Set the `verapdf.version` Maven property in your project's POM to the version
of the veraPDF artifacts you want to use.

### javax vs jakarta
The implementation above depends on javax. If your project uses jakarta, you should use the alternative dependency:

```xml
<dependency>
  <groupId>org.verapdf</groupId>
  <artifactId>validation-model-jakarta</artifactId>
  <version>${verapdf.version}</version>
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
You only need to initialise once. To validate a file called `mydoc.pdf`
against the PDF/A-1b specification, use the following code:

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
When detected flavours use different PDF specifications, follow the
[guidance on incompatible flavours](#validating-incompatible-flavours) below.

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

### Validating incompatible flavours

A document may declare conformance to standards based on different PDF specifications.
veraPDF can validate several flavours together only when they share the same
underlying PDF specification:

| Underlying PDF specification | Compatible flavours |
|---|---|
| PDF 1.4 | PDF/A-1 |
| PDF 1.7 | PDF/A-2, PDF/A-3, PDF/UA-1 |
| PDF 2.0 | PDF/A-4, PDF/UA-2, WTPDF |

This grouping describes compatibility within a validation run; it does not
establish that a document conforms to the selected standards.

When `createValidator(flavours)` receives incompatible flavours, it retains
the flavours compatible with the **first flavour** and logs a warning for each
skipped flavour. Consequently, `validateAll()` does not necessarily return a
result for every flavour supplied. This restriction also applies to the automatic
detection, fallback and family-selection examples above.

To validate every detected claim, partition the flavours by their underlying PDF
specification and validate each group separately. The following example uses a
fresh parser for each group:

```java
import java.io.FileInputStream;
import java.util.ArrayList;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

import org.verapdf.gf.foundry.VeraGreenfieldFoundryProvider;
import org.verapdf.pdfa.Foundries;
import org.verapdf.pdfa.PDFAParser;
import org.verapdf.pdfa.PDFAValidator;
import org.verapdf.pdfa.flavours.PDFAFlavour;
import org.verapdf.pdfa.results.ValidationResult;

public class ValidateDetectedFlavours {

    public static void main(String[] args) throws Exception {
        String filename = "mydoc.pdf";
        VeraGreenfieldFoundryProvider.initialise();

        List<PDFAFlavour> detectedFlavours;
        try (FileInputStream input = new FileInputStream(filename);
             PDFAParser parser =
                     Foundries.defaultInstance().createParser(input)) {
            detectedFlavours = new ArrayList<>(parser.getFlavours());
        }

        if (detectedFlavours.isEmpty()) {
            System.out.println(
                    "No supported conformance claims were detected.");
            return;
        }

        Map<PDFAFlavour.PDFSpecification, List<PDFAFlavour>> groups =
                new LinkedHashMap<>();

        for (PDFAFlavour flavour : detectedFlavours) {
            PDFAFlavour.PDFSpecification specification =
                    flavour.getPart().getPdfSpecification();

            groups.computeIfAbsent(
                    specification, key -> new ArrayList<>()).add(flavour);
        }

        for (List<PDFAFlavour> flavours : groups.values()) {
            // Each group contains only mutually compatible flavours.
            try (FileInputStream input = new FileInputStream(filename);
                 PDFAParser parser = Foundries.defaultInstance()
                         .createParser(input, flavours.get(0));
                 PDFAValidator validator = Foundries.defaultInstance()
                         .createValidator(flavours)) {

                for (ValidationResult result : validator.validateAll(parser)) {
                    System.out.println(
                            result.getPDFAFlavour() + ": "
                            + (result.isCompliant() ? "PASS" : "FAIL"));
                }
            }
        }
    }
}
```

The initial parser detects the conformance claims. Each subsequent parser is
initialized with an explicit flavour from its group, and `validateAll()` sets
the parser's associated flavours to those retained by the validator.

Copying the detected list before validation preserves the original claims.
Reopening the document for each group also avoids reusing parser state across
incompatible PDF specifications.

The example propagates processing exceptions to the caller. A parsing or
validation exception means that processing did not complete; it should be
handled separately from a completed validation result reporting nonconformance.

The veraPDF Processor
---------------------
There's a higher level processor API aimed at developers wanting to combine the
low-level components. You can read more in on the [processor page](processor).
