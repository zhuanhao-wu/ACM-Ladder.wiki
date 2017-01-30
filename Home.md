# Building development environment
## Ubuntu (Rough)
**Not finished yet.**

*Only tested on 16.04*

0. Install `git`
1. Install [rvm](http://rvm.io/)
2. Install Ruby 2.3 with rvm: `rvm install 2.3` *Possibly you would like to use a new environment*
3. Use Ruby 2.3: `rvm use 2.3`
4. Install `bundle`: `gem install bundle`
5. `cd` to your working directory, clone repo: `git clone https://github.com/allen-ng/ACM-Ladder.git` then go into it: `cd ACM-Ladder`
6. Install required gems: `bundle install --without production`

