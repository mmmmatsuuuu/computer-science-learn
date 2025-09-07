# ベースイメージ
FROM python:3.12-slim

# 必要に応じてOSパッケージを追加
RUN apt-get update && apt-get install -y \
    git \
    vim \
    && rm -rf /var/lib/apt/lists/*

# pipアップデートとよく使うツール
RUN pip install --upgrade pip \
    && pip install ipython black pytest

# 作業ディレクトリ
WORKDIR /workspace

# コンテナ起動時のデフォルト
# CMD ["ipython"]
