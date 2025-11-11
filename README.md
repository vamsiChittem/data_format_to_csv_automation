# data_format_to_csv_automation
!pip install pandas
import json
import logging
from pathlib import Path
from collections import Counter
import xml.etree.ElementTree as ET

import pandas as pd

# ---------------------- Logging setup ---------------------- #
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(message)s"
)


# ---------------------- CSV handler ------------------------ #
def convert_csv(input_path: Path, output_path: Path):
    """
    Normalize CSV/TSV/TXT into a standard comma-separated UTF-8 CSV.
    Uses chunked reading to handle large files.
    """
    logging.info(f"Converting CSV-like file: {input_path}")

    ext = input_path.suffix.lower()
    if ext == ".tsv":
        delimiter = "\t"
    else:
        delimiter = None  # let pandas infer

    chunks = pd.read_csv(
        input_path,
        sep=delimiter,
        dtype=str,
        encoding="utf-8-sig",
        engine="python",
        chunksize=100_000,  # adjust if needed
    )

    first_chunk = True
    for chunk in chunks:
        if first_chunk:
            chunk.to_csv(output_path, index=False, encoding="utf-8-sig", mode="w")
            first_chunk = False
        else:
            chunk.to_csv(output_path, index=False, encoding="utf-8-sig", mode="a", header=False)

    logging.info(f"CSV written: {output_path}")


# ---------------------- JSON handler ----------------------- #
def convert_json(input_path: Path, output_path: Path):
    """
    Convert JSON / NDJSON to CSV.
    Tries a few patterns:
      1. Line-delimited JSON (one JSON per line)
      2. Array of objects
      3. Single object with nested arrays (best-effort flatten)
    """
    logging.info(f"Converting JSON file: {input_path}")

    df = None

    # 1) Try NDJSON / line-delimited JSON
    try:
        df = pd.read_json(input_path, lines=True, dtype=str)
        logging.info("Parsed as line-delimited JSON (lines=True).")
    except Exception:
        pass

    # 2) Try regular JSON
    if df is None:
        with open(input_path, "r", encoding="utf-8-sig") as f:
            data = json.load(f)

        if isinstance(data, list):
            df = pd.json_normalize(data)
            logging.info("Parsed as JSON array of objects.")
        elif isinstance(data, dict):
            list_keys = [k for k, v in data.items() if isinstance(v, list)]
            if list_keys:
                key = list_keys[0]
                df = pd.json_normalize(data[key])
                logging.info(f"Parsed dict JSON using list under key '{key}'.")
            else:
                df = pd.json_normalize(data)
                logging.info("Parsed dict JSON into a single-row table.")
        else:
            raise ValueError("Unsupported JSON structure")

    df = df.astype(str)
    df.to_csv(output_path, index=False, encoding="utf-8-sig")
    logging.info(f"CSV written: {output_path}")


# ---------------------- XML handler ------------------------ #
def detect_record_tag(root: ET.Element) -> str:
    """
    Heuristic: find the most frequent child tag in the XML.
    Used as the 'row' element.
    """
    tags = [child.tag for child in root.iter() if list(child)]
    if not tags:
        return root.tag
    most_common_tag, _ = Counter(tags).most_common(1)[0]
    return most_common_tag


def convert_xml(input_path: Path, output_path: Path):
    """
    Convert XML to CSV using a best-effort heuristic:
      - Detects a 'record' tag that repeats frequently.
      - Each record becomes a row.
      - Child elements become columns.
    """
    logging.info(f"Converting XML file: {input_path}")

    tree = ET.parse(input_path)
    root = tree.getroot()

    record_tag = detect_record_tag(root)
    logging.info(f"Detected record tag: {record_tag}")

    rows = []
    for elem in root.iter(record_tag):
        row = {}
        for child in elem:
            if list(child):
                texts = []
                for sub in child.iter():
                    if sub.text and sub.text.strip():
                        texts.append(sub.text.strip())
                row[child.tag] = " ".join(texts)
            else:
                row[child.tag] = (child.text or "").strip()
        if row:
            rows.append(row)

    if not rows:
        logging.warning(f"No rows detected in XML: {input_path}")
        return

    df = pd.DataFrame(rows)
    df = df.astype(str)

    df.to_csv(output_path, index=False, encoding="utf-8-sig")
    logging.info(f"CSV written: {output_path}")


# ---------------------- Dispatcher ------------------------- #
def convert_file(input_path, output_dir="output_csv"):
    """
    Convert a single file (CSV/TSV/TXT/JSON/NDJSON/XML) to CSV.
    """
    input_path = Path(input_path)
    output_dir = Path(output_dir)
    ext = input_path.suffix.lower()

    output_dir.mkdir(parents=True, exist_ok=True)
    output_path = output_dir / (input_path.stem + ".csv")

    try:
        if ext in [".csv", ".tsv", ".txt"]:
            convert_csv(input_path, output_path)
        elif ext in [".json", ".ndjson"]:
            convert_json(input_path, output_path)
        elif ext == ".xml":
            convert_xml(input_path, output_path)
        else:
            logging.warning(f"Skipping unsupported file type: {input_path.name}")
            return None
        return output_path
    except Exception as e:
        logging.error(f"Failed to convert {input_path}: {e}")
        return None


def convert_folder(input_folder, output_dir="output_csv", recursive=False):
    """
    Convert all supported files in a folder to CSV.
    """
    input_folder = Path(input_folder)
    output_dir = Path(output_dir)
    output_dir.mkdir(parents=True, exist_ok=True)

    if recursive:
        paths = input_folder.rglob("*")
    else:
        paths = input_folder.glob("*")

    converted_files = []

    for p in paths:
        if p.is_file():
            result = convert_file(p, output_dir)
            if result is not None:
                converted_files.append(result)

    logging.info(f"Total converted files: {len(converted_files)}")
    return converted_files

from google.colab import files

uploaded = files.upload()  # Select one or more files from your system
uploaded


input_file = "/content/data.json"   # change this to your file
output_dir = "/content/output_csv"          # will be created if not present

csv_path = convert_file(input_file, output_dir=output_dir)
print("Converted CSV path:", csv_path)

from google.colab import files

files.download("/content/output_csv/data.csv")


    
