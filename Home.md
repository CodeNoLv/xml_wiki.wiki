# Generate final XML


`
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
`
