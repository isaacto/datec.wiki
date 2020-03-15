# datec: Python Date Command

## Rationale

The package grows out of the frustration that I cannot easily specify something like the following in a shell script:

* The next 6pm from now.
* The next Wednesday from 2 days ago.
* The last occurrence of the 31st of any month.

You might recall that the "date" Linux command does something similar.  Unluckily, the command never stops letting me down.  For the first problem, you are supposed to manually check whether the current time is before 6pm, and either write "date -d 6pm" or "date -d '6pm tomorrow'" depending on the answer (never mind the resulting race condition in many usages).  For the second problem the manual looks as if it is possible:

> The explicit mention of a day of the week will forward the date (only if
> necessary) to reach that day of the week in the future.

But doing what implied by the manual doesn't work: if you write "date -d '+2 day Monday'" you end up adding two days from the coming Monday, and reversing the order "date -d 'Monday +2 day'" produces the same result!  You end up finding the weekday today, and manually compute the mod 7 difference between that and 3, checking that it is at most 5, subtract 7 if not, and finally add it to the date today.  The third problem... I don't know of any answer except a manual shell loop.

Any time you find that you can specify something exactly and easily in words, but not in your favorite programming language, there is a problem.

But my favorite programming language is not shell scripts!  So I look at Python, my favorite programming language.  It does have some tools in the form of the dateutil package... except that none of the above is directly supported!

That is the starting point of datec.

At the beginning, I tried writing a package to mimic the functionality of the "date" command.  But soon I notice that I'm barking on the wrong tree.  Who really need a zillion methods to specify the same date?!  The problem is that I cannot reliably compute a date by following simple description.  If you really need a flexible way you can always use the "date" command directly:

    datec $(date +%FT%T.%N -d yesterday) +2wed

Of course you can use the same method to print the date only or in any other format:

    date +%F -d $(datec -1day +2wed)

## Command line

You can use the command line to answer all these questions, printing the resulting datetime in YYYY-mm-ddTHH:MM:SS.ffffff format:

* `datec +1x18:0:0.0` computes the next (+1x means forward one occurence) 6pm (specify it completely, unspecified fields are left unchanged from the current datetime).
* `datec -2day +1wed` finds two days before (-2day) the current datetime, and forward to the next Wednesday (+1wed).
* `datec -1x--31` gives you the last occurrence of day 31 of any month.

The commands are chosen to be readable with a tiny amount of learning, so the format can easily be described.  A command is one of:

* `<n><period>`, where `<n>` is an explicitly positive or negative number, and `<period>` is one of year, month, day, hour, minute, second or microsecond.  This steps forward or backward the current datetime by that number of periods.
* `<n><weekday>`, where `<n>` is an explicitly positive or negative number or empty, and weekday is one of sun, mon, tue, wed, thu, fri and sat.  If empty it sets to that weekday of the current week, starting from Sunday.  If non-zero it steps forward or backward the current datetime by that number of occurrence of the weekday.
* `<n><YYYY>-<mm>-<dd>T<HH>:<MM>:<SS>.<ffffff>`, where `<n>` is an explicitly positive or negative number or empty, and the rest are parts of a datetime where some of them may be empty.  The non-empty parts must be consecutive, and the `<YYYY>` part is allowed only if `<n>` is empty.  Empty `<n>` means setting the fields, positive or negative `<n>` means to step forward or backward by a number of occurrence of the specified partial days.  So if you want to leave the date or time empty, the string would look like `--T<HH>:<MM>:<SS>.<ffffff>` or `<n><YYYY>-<mm>-<dd>T::`.  This `--T` and `T::.` may be omitted in such cases.

In general, fields after the specified fields are left unchanged: stepping forward by week leaves the time unchanged.  But if you step by month you may get a datetime with different day number, if the result is an invalid and the program shift the result back until there is a valid date.

## Programmatic usage

You can use the functionality in your program by import'ing the datec module.  After that, you can create command objects and add to the datetime.  For example, the three examples above are represented by:

* datetime.datetime.now() + datec.PartialDate(1, hour=18, minute=0, second=0, microsecond=0)
* datetime.datetime.now() + datec.Period(-2, "day") + datec.Weekday(1, datec.WED)
* datetime.datetime.now() + datec.PartialDate(-1, day=31)

Alternatively you can use the parse class method of the above classes to parse the strings, like:

* datetime.datetime.now() + datec.parse("1x18:0:0.0")

Or you can use the parse function to parse any string, like:

* datetime.datetime.now() + datec.parse("1x18:0:0.0")

## Efficiency

In many cases the system simply forward the command to dateutil.relativedelta, which is quite fast.
partial date shifting is a little tricky, though.
If the specified parts of datetime are all hours or finer, then I just add periods just larger than largest part.
For shifting days and months, I simply does the same use a loop,
and attempt to set the parts specified (skipping to the next if that is invalid).
For example, if I want to skip two repetitions of --31 from 2019-06-30,
I try to set to day 31, found that it is invalid (2019-06-31).
Then the library skip one month ahead and repeat, this time finding 2019-07-31 is a valid date.
Because I want two repetitions,
the same procedure of skipping one month and then setting the date parts is done once more,
producing 2019-08-31.
Luckily, because the units are large enough, the efficiency is quite okay.

## Caveats

This is a simple program...

* No handling of timezone.
* No handling of DST.
* No handling of leap seconds.
* Only calculate datetimes.  Not date, not time, not time differences, not number of occurrences, etc.
