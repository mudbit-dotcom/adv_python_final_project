
Data

The main source of this data was openbeautyfacts.org. Other sources involve the European Chemicals Agency
You can reuse this data by downloading the csv file from openbeautyfacts.org or using openfoodfacts.org's API key.

Methodology

I used the API key from openfoodfacts.org. I then filtered for beauty products using python. 

Using pandas, I separated cosmetics into six commonly used categories: face wash, lip balms, lotions, shampoo, conditioner, and sunscreen. I then filtered through these categories for brand name, the ingredients, and the country tag of where it’s sold. I also made a larger dictionary named “all_products” to create a data frame to analyze the ingredients. 

Outputs

You can see the output of the full data set which contains all cosmetics from openbeautyfacts.org in beauty_data.jsonl. You can find a cleaned output of all the categories's ingredients, product type, and brand name in cosmetics.json.

Running the analysis yourself

You can run the analysis yourself. To do so, you'll just need python and either Microsoft Excel or Google sheets to access the .csv file.

License

All code in this repository is available under the MIT License. The data file in the output/ directory is available under the Creative Commons Attribution 4.0 International (CC BY 4.0) license. All files in the data/ directory are released into the public domain. This project was created by Niya Doyle, a data journalism student at CUNYCCraig Newmark Graduate School of Journalism
