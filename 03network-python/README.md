## 🐳 Python on Docker — 環境構築案

目的別にだいたい2パターンあります：

1. **基本Python**（軽量で学習・実験用）
2. **データ分析/機械学習込み**（pandas, numpy, matplotlib, scikit-learn, jupyter など）

今回はまず基本Pythonからやりましょう。その後必要なら分析用に別イメージを作るのが吉。

---

### 🛠️ Dockerfile（基本Python用）

作業用ディレクトリ例: `python-docker/`

```dockerfile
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
CMD ["ipython"]
```

---

### 🛠️ Dockerfile（データ分析用／Jupyter付き）

もし授業やAI実験でも使いたいならこっち：

```dockerfile
FROM python:3.12-slim

RUN apt-get update && apt-get install -y \
    build-essential \
    git \
    vim \
    && rm -rf /var/lib/apt/lists/*

RUN pip install --upgrade pip \
    && pip install \
    ipython \
    jupyter \
    pandas \
    numpy \
    matplotlib \
    scikit-learn \
    seaborn

WORKDIR /workspace

EXPOSE 8888

CMD ["jupyter", "notebook", "--ip=0.0.0.0", "--allow-root", "--no-browser"]
```

---

## 🚀 ビルドと起動

1. Dockerイメージのビルド

```bash
docker build -t 03network-python .
```

2. コンテナ起動（基本Python用）

```bash
docker run -it --rm -v $(pwd):/workspace 03network-python
```

3. Jupyter付きなら：

```bash
docker run -it --rm -v $(pwd):/workspace -p 8888:8888 03network-python
```

→ ログに出てくるURL（`http://127.0.0.1:8888/?token=...`）をブラウザで開けばOK。

---

💡 補足：

* VS Codeを使うなら**Dev Containers**か**Remote - Containers**を使うと、Docker上のPythonとVS Codeが直接つながって便利。
* パッケージの分離を徹底したい場合、プロジェクトごとにrequirements.txtを用意して `pip install -r requirements.txt` にするといい。
