// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC721/ERC721.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

/**
 * @title BasitNFT
 * @dev Basit bir NFT kontratı - mint, transfer ve metadata özellikleri içerir
 */
contract BasitNFT is ERC721, Ownable {
    // NFT sayacı - her yeni NFT için otomatik artan ID
    uint256 private _tokenIdCounter;
    
    // Token ID'den metadata URI'sine mapping
    mapping(uint256 => string) private _tokenURIs;
    
    // Maksimum NFT sayısı
    uint256 public maxSupply;
    
    // Mint fiyatı (wei cinsinden)
    uint256 public mintPrice;
    
    /**
     * @dev Constructor - kontrat deploy edilirken çalışır
     * @param _name NFT koleksiyonunun adı
     * @param _symbol NFT koleksiyonunun sembolü
     * @param _maxSupply Maksimum basılabilecek NFT sayısı
     * @param _mintPrice Bir NFT basma fiyatı (wei cinsinden)
     */
    constructor(
        string memory _name,
        string memory _symbol,
        uint256 _maxSupply,
        uint256 _mintPrice
    ) ERC721(_name, _symbol) Ownable(msg.sender) {
        maxSupply = _maxSupply;
        mintPrice = _mintPrice;
    }
    
    /**
     * @dev Yeni bir NFT basar (mint eder)
     * @param _to NFT'nin gönderileceği adres
     * @param _tokenURI NFT'nin metadata URI'si
     */
    function mint(address _to, string memory _tokenURI) public payable {
        // Maksimum supply kontrolü
        require(_tokenIdCounter < maxSupply, "Maksimum NFT sayisina ulasildi");
        
        // Fiyat kontrolü
        require(msg.value >= mintPrice, "Yetersiz odeme");
        
        // Yeni token ID
        uint256 tokenId = _tokenIdCounter;
        _tokenIdCounter++;
        
        // NFT'yi bas
        _safeMint(_to, tokenId);
        
        // Metadata URI'sini kaydet
        _tokenURIs[tokenId] = _tokenURI;
    }
    
    /**
     * @dev Sadece kontrat sahibi yeni NFT basabilir (ücretsiz)
     * @param _to NFT'nin gönderileceği adres
     * @param _tokenURI NFT'nin metadata URI'si
     */
    function ownerMint(address _to, string memory _tokenURI) public onlyOwner {
        require(_tokenIdCounter < maxSupply, "Maksimum NFT sayisina ulasildi");
        
        uint256 tokenId = _tokenIdCounter;
        _tokenIdCounter++;
        
        _safeMint(_to, tokenId);
        _tokenURIs[tokenId] = _tokenURI;
    }
    
    /**
     * @dev Token URI'sini döndürür (metadata)
     * @param tokenId NFT'nin ID'si
     */
    function tokenURI(uint256 tokenId) public view override returns (string memory) {
        require(ownerOf(tokenId) != address(0), "Token mevcut degil");
        return _tokenURIs[tokenId];
    }
    
    /**
     * @dev Mint fiyatını günceller (sadece owner)
     * @param _newPrice Yeni fiyat (wei cinsinden)
     */
    function setMintPrice(uint256 _newPrice) public onlyOwner {
        mintPrice = _newPrice;
    }
    
    /**
     * @dev Kontrattaki ETH'yi owner'a gönderir
     */
    function withdraw() public onlyOwner {
        uint256 balance = address(this).balance;
        require(balance > 0, "Bakiye yetersiz");
        payable(owner()).transfer(balance);
    }
    
    /**
     * @dev Toplam basılmış NFT sayısını döndürür
     */
    function totalSupply() public view returns (uint256) {
        return _tokenIdCounter;
    }
}
