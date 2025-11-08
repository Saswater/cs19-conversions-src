# temp-cs19-conversions
This is a nifty little program repurposed from an old project of mine, initially used for graphing different types of activity over time, e.g. from Discord, Google, Facebook, etc. It demonstrates how even rudimentary graphing of such data can reveal patterns in a user's schedule.

## Setup

Because I didn't know Matplotlib was a thing when I initially made this, this tool unfortunately needs Pygame for the drawing process. Upside is, you can see the graphing happen in real time!  
  
1. Make a new venv if needed with `python -m venv .venv`, `source .venv/bin/activate`
2. Install the two requirements with `pip install -r reqs.txt`
  
Now, run the program either by dragging and dropping a `.csv` file onto the script, or by directly running the script and writing the filename of the `.csv`. You can modify the options to graph with different granularities, but my go-to is `1,2,3`.


## Random tip

`my.brown.edu` doesn't seem to allow you to download your "Wireless connections" data - the CSV file downloaded is always blank - which is a shame considering it's the field with the most amount of juicy data. But fear not - you can scrape it off your browser easily!  
  
1. go to `my.brown.edu/data-privacy` and make sure you're logged in
2. `ctrl + shift + c` to open your browser's developer mode
3. click on the `Network` tab
4. reload the page to record HTTPS requests sent by your browser
5. search `wireless?doAsUserId` to filter for the request that grabs the wireless data (or any other table)
6. click on it, then go to `Response` to see the full JSON (toggle `Raw` if you wanna copy it)