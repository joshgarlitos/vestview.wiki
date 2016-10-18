Current database scheme we have in mind:

{
   symbol: "COMPANY_SYMBOL",
   quotes: {
       {
          date: 'YYYY-MM-DD',
          values: { open: 1, high: 1, low: 1, close: 1, volume: 100 }
       },
       {
          date: 'YYYY-MM-DD',
          values: { open: 1, high: 1, low: 1, close: 1, volume: 100 }
       }, ...
   }
}

Quotes will have data from past month.