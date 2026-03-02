# Invoice Generator

Simple Spring Boot application to generate PDF invoices with customer details.

## Features

- Enter customer details (Name, Address, GSTIN)
- Enter item details (Description, Quantity, Rate)
- Auto-calculates Amount, CGST (9%), SGST (9%), and Total
- Generates professional PDF invoice
- Downloads invoice automatically

## Setup

1. **Run Application**
```bash
cd /Users/ssanyaa/Downloads/invoice-generator
mvn spring-boot:run
```

2. **Access Application**
```
http://localhost:8082
```

## Usage

1. Fill in the form:
   - Invoice Number (e.g., INV-001)
   - Customer Name
   - Customer Address
   - Customer GSTIN
   - Item Description
   - Quantity
   - Rate

2. Click "Generate & Download Invoice PDF"

3. PDF will be downloaded automatically

## Customization

**To change your company details**, edit:
`src/main/java/com/invoice/generator/service/InvoiceService.java`

Change these lines:
```java
document.add(new Paragraph("YOUR COMPANY NAME")
document.add(new Paragraph("Your Company Address")
document.add(new Paragraph("GSTIN: YOUR_GSTIN")
```

## Invoice Format

- Company Header (Your details)
- Invoice Number & Date
- Customer Details (Bill To)
- Items Table
- Tax Calculation (CGST 9% + SGST 9%)
- Total Amount

## Tech Stack

- Spring Boot 3.2.0
- Thymeleaf (Server-side rendering)
- iText7 (PDF generation)
- Java 17
