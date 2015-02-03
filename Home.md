# Generate final XML

Final XML is generated for every user inside their directory.
Every bill is generated in element "StoreDoc". Every bill under "StoreDoc" has main fields. Every bill under "StoreDoc" has one or many info elements. Info element is wrapped "StoreDocLine" and consists of info fields.

## Final XML fields

**Main fields**
* DocDate - Document date
* DocNo - Document number
* DocPartnerName - Document partner name
* DocTypeAbbreviation - Document type
* DocCurrency - Document currency

**Info fields**
* LineProductBarCode - Product identifier
* LineQuantity - Product quantity
* LinePrice - Product price

## Document types
Under every user every document type has it's own directory named after document type. Every document type has "Process" class. "Process" class name is created by this pattern: "process_" + "document type directory name". For example, if document type is beeing placed in every user directory under directory "lattelecom_pdf" than for this document type "Process" class name will be "process_lattelecom_pdf".

## "Process" classes

**Every process class template:**
```C#
public class process_class_name : finalDocument
{
	public override void run(FileInfo[] files)
	{

	}
}
```
Go to [Document types](https://github.com/CodeNoLv/xml_wiki/wiki#document-types) to see how "Process" class name is beeing created. Every "Process" class inherit finalDocument abstract class. Application will run every "Process" class method "run()" and give as method parameter list of FileInfo for every file which have to be processed.

**Every process class template:**
```C#
bill bill1 = new bill ();

bill1.addMainRow ("DocDate", "DocDate1");
bill1.addMainRow ("DocNo", "DocNo2");
bill1.addMainRow ("DocPartnerName", "DocPartnerName3");
bill1.addMainRow ("DocTypeAbbreviation", "DocTypeAbbreviation4");
bill1.addMainRow ("DocCurrency", "DocCurrency5");

billInfo billInfo1 = new billInfo ();
billInfo1.addInfoRow ("LineProductBarCode", "LineProductBarCode");
billInfo1.addInfoRow ("LineQuantity", "LineQuantity");
billInfo1.addInfoRow ("LinePrice", "LinePrice");
bill1.addInfo (billInfo1);

billInfo billInfo2 = new billInfo ();
billInfo2.addInfoRow ("LineProductBarCode", "LineProductBarCode2");
billInfo2.addInfoRow ("LineQuantity", "LineQuantity2");
billInfo2.addInfoRow ("LinePrice", "LinePrice2");
bill1.addInfo (billInfo2);

this.appendBill (bill1);`
bill bill1 = new bill ();

bill1.addMainRow ("DocDate", "DocDate1");
bill1.addMainRow ("DocNo", "DocNo2");
bill1.addMainRow ("DocPartnerName", "DocPartnerName3");
bill1.addMainRow ("DocTypeAbbreviation", "DocTypeAbbreviation4");
bill1.addMainRow ("DocCurrency", "DocCurrency5");

billInfo billInfo1 = new billInfo ();
billInfo1.addInfoRow ("LineProductBarCode", "LineProductBarCode");
billInfo1.addInfoRow ("LineQuantity", "LineQuantity");
billInfo1.addInfoRow ("LinePrice", "LinePrice");
bill1.addInfo (billInfo1);

billInfo billInfo2 = new billInfo ();
billInfo2.addInfoRow ("LineProductBarCode", "LineProductBarCode2");
billInfo2.addInfoRow ("LineQuantity", "LineQuantity2");
billInfo2.addInfoRow ("LinePrice", "LinePrice2");
bill1.addInfo (billInfo2);

this.appendBill (bill1);
```