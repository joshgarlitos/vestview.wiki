Current database scheme we have in mind: <br/>
<br/>
{ <br/>
   &emsp; symbol: "COMPANY_SYMBOL", <br/>
   &emsp; quotes: { <br/>
   &emsp;&emsp;    { <br/>
   &emsp;&emsp;&emsp;       date: 'YYYY-MM-DD', <br/>
   &emsp;&emsp;&emsp;       values: { open: 1, high: 1, low: 1, close: 1, volume: 100 } <br/>
   &emsp;&emsp;    }, <br/>
   &emsp;&emsp;    { <br/>
   &emsp;&emsp;&emsp;       date: 'YYYY-MM-DD', <br/>
   &emsp;&emsp;&emsp;       values: { open: 1, high: 1, low: 1, close: 1, volume: 100 } <br/>
   &emsp;&emsp;    }, ... <br/>
   &emsp; } <br/>
} <br/>
<br/>
Quotes will have data from past month.