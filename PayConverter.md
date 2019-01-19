# What it is
An easy way to compare a salaries and hourly rates.
Unlike most converters this incorporates vacation days, public holidays, and if weekends are a given.
Additionally this shows how an additional paid vacation day effectively raises overall pay.

# Where it is going
Once the latest government shutdown is over I want to add in cost of living for better direct comparisons. Too many people have been screwed by moving to a more expensive area for a salary "increase".

# Simple Examples
```
	require('./PayConverter')
	let myoffers = [
		{'hourly':25},
		{'salary':50000},
		{'salary':55000},
		{'salary':45000},
		{'hourly':22}];
	let d = myoffers.reduce(function(acc, inc){
		let c = new PayConverter();
		if(inc.hourly){
			c.setHourly(inc.hourly);
		}
		else if(inc.salary){
			c.setSalary(inc.salary);
		}
		return acc = c.getHourly() > acc.getHourly() ? c: acc;
		
	}, new PayConverter());
	console.log(d);
```
# Complex Examples
 TODO