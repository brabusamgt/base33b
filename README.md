# base33b
Base NFT Metadata Fetcher Python:
metadata_url = contract.functions.tokenURI(1).call()
print(requests.get(metadata_url).json())
