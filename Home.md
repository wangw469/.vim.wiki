````
git config --global http.proxy http://userName:password@127.0.0.1:9900

mkdir -p ~/.vim/autoload ~/.vim/bundle && \
curl -LSso ~/.vim/autoload/pathogen.vim https://tpo.pe/pathogen.vim

mkdir -p ~/.vim/autoload ~/.vim/bundle && \
cd ~/.vim && git clone https://github.com/tpope/vim-pathogen.git

cd ~/.vim/bundle && git clone https://github.com/rking/ag.vim ag

cd ~/.vim/bundle
git clone https://github.com/kien/ctrlp.vim

cd ~/.vim/bundle
git clone https://github.com/scrooloose/nerdtree

cd ~/.vim/bundle
git clone https://github.com/easymotion/vim-easymotion

cd ~/.vim/bundle
git clone https://github.com/vim-scripts/vim-auto-save

git clone https://github.com/bronson/vim-trailing-whitespace.git
git clone https://github.com/godlygeek/tabular