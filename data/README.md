# Data Directory

This directory contains the knowledge base data for the PTSP RAG system.

## Structure

- `scraped/` - Original PTSP documentation files
- `scraped_dpmptsp/` - DPMPTSP specific documents  
- `scraped_ptsp_indonesia/` - Indonesia-wide PTSP data

## Note

Large data files are excluded from the repository. 
In production, these directories will be populated during deployment or data ingestion.

## Setup

To populate data locally:
```bash
python enhanced_ingest.py
```