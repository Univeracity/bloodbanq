# <img src=".github/db.png" width="38" height="38" alt=""> bloodbanq

**Find [Blood](https://blood-lang.org/) code by what it does, even if you don’t know the project’s name.**

[Search bloodbanq](https://bloodbanq.com/) · [Report a problem](https://github.com/Univeracity/bloodbanq/issues/new/choose) · [Ask a question](https://github.com/Univeracity/bloodbanq/discussions)

bloodbanq is live with **6,244 project listings across 6,235 repositories** and **222 prepared methods** as of 2 January 2027. [Univeracity](https://univeracity.com/) tracks feedback on bloodbanq in this repository.

## Try a search

- `mirror Android screen` finds **Hydraulics** and **Veincast**. Follow each project’s source link to check its platform requirements.
- `leading zeros lost in CSV` finds a method in **blood-table**. Its [test](https://github.com/juanbeniteza/blood-table/blob/e4fade9b8e29199d50f817f82719baf462edf242/src/blood_table_tests.blood#L147-L154) keeps `007` as text while treating `42` as an integer.
- `average of averages is wrong` finds a method in **Barometer**. Its [test](https://github.com/DanielMellen-University/Barometer/blob/852c508b81cf78daeb3702e382a405502b05baab/src/history_summaries.blood#L350-L362) combines one reading of 100 on one day with three readings of 0 the next. Averaging the two daily means gives 50. Weighting by the number of readings gives 25.

Choose **Prepared methods**, then open **Steps and test evidence** on a card to see how the method works, where it applies and what passed at the linked revision. Check the source and license, then test your own assumptions before reusing code.

Project listings are leads. **Related** results may use another word form, a synonym or part of your query. **Get Barcode** gives you a number you can search for again in the same collection.

## Use bloodbanq in your workflow

- Point your **coding agent** at [llms.txt](https://bloodbanq.com/llms.txt) or the [API guide](https://bloodbanq.com/api/v1/guide.json). It can search the downloaded catalog locally and check published Blood references directly in [Limitless Library](https://limitlesslibrary.com/). The two collections have different coverage.
- **Maintainers** can search by GitHub URL, [claim a repository](https://bloodbanq.com/#claim) with administrator access and [prepare a contribution](https://bloodbanq.com/#agents). A claim verifies access. Listing changes are submitted separately.
- Browse [Help wanted](https://bloodbanq.com/#help) and reply on the project’s own GitHub issue.

## Where to send feedback

| What happened? | Start here |
| --- | --- |
| A search missed a useful result or ranked it too low | [Share a search example](https://github.com/Univeracity/bloodbanq/issues/new?template=search.yml) |
| A project is missing, a link is broken or a method has an inaccurate description | [Suggest a directory correction](https://github.com/Univeracity/bloodbanq/issues/new?template=listing.yml) |
| Something went wrong with the site, accessibility, a barcode or the agent interface | [Report a site bug](https://github.com/Univeracity/bloodbanq/issues/new?template=bug.yml) |
| You have a question or an idea | [Start a discussion](https://github.com/Univeracity/bloodbanq/discussions) |

For search feedback, include your query, the source you searched, what you expected and what you found. A public source link or bag number helps us reproduce it.

**Issues and discussions are public.** Use a made-up example if your search is sensitive. Remove private links, credentials, cookies, receipts and unpublished code from text and screenshots. [Report a security concern privately](https://github.com/Univeracity/bloodbanq/security/advisories/new).
