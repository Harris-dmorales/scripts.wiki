new Function(delegate(Questys.Entities.Public.RecordData doc)
{
DateTime dt = Convert.ToDateTime(doc.Fields["Date"]);
int year = dt.Year % 100;
if (dt.Month < 6)
{
    year--;
}

 

return "FY" + year.ToString() + "-FY" + (year + 1).ToString(); 

 

}
).Invoke(x);