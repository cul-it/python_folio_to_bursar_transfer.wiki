# Credits

When an item is returned the fee/fine is refunded and credited to the users account at the same time. This means that you can not pragmatically catch when an item is returned and credit the user's account.
this system looks at the "refunds to process manually report" and builds its refund data from there. since this report can be re-ran over and over again it is possible to set up this system to pull overlapping dates and therefor get duplicate credits.

