Introduction 

For this project, I explored how QR codes store information, how error correction works, and how scammers misuse QR codes. I used the official DENSO WAVE QR Code documentation to understand the technical structure and error-correction system. I also reviewed cybersecurity information from the Federal Trade Commission (FTC) and the FBI to identify real-world QR code scams.

I focused on three areas:

How text, numbers, and website links are converted into QR code patterns.

How the four error-correction levels affect a QR code's ability to recover damaged information.

How criminals use QR codes to redirect people to fake websites and steal personal information.

QR Code Structure and Encoding

A QR code is made up of small black and white squares called modules. These modules represent encoded information. QR codes use different encoding modes, including numeric, alphanumeric, byte, and Kanji. The information is organized into data codewords, while additional information helps scanners identify and read the code.

The three large squares in the corners help a scanner recognize the QR code's position and orientation. Other patterns help with alignment and timing. A scanner uses these features to locate and interpret the encoded information.

Comparison of Error-Correction Levels

QR codes use Reed-Solomon error correction to recover information when part of a code is damaged or unreadable. According to DENSO WAVE, there are four levels:

Level

Approximate recovery rate

Main characteristic

L (Low)

7%

Less error correction, more data capacity

M (Medium)

15%

Balanced protection and capacity

Q (Quartile)

25%

Greater protection against damage

H (High)

30%

Highest error-correction capability

The results show that higher error-correction levels provide more protection but use additional space for recovery information. This can reduce the amount of original information that can be stored in a QR code.

These percentages refer to codewords, not a guaranteed percentage of the visible QR code that can be covered. Damage to important positioning patterns can also prevent a scanner from reading the code.

QR Code Security Risks

QR codes can also create cybersecurity risks because users cannot easily see the destination of a link before scanning it. This type of QR code phishing is commonly called quishing.

Some examples include:

Fake QR code stickers placed over legitimate parking payment codes.

QR codes sent through fraudulent emails and text messages.

Fake delivery notices asking people to scan a code.

Unsolicited packages containing QR codes that direct people to suspicious websites.

The FTC warns that scammers use QR codes to direct victims to fake websites where they may steal passwords and financial information. The FBI has also warned about fraudulent QR codes included in unsolicited packages.

Findings and Explanation

My research shows that QR codes combine information storage, error correction, and easy scanning in one technology. The four error-correction levels demonstrate a trade-off between data capacity and protection. Level L provides more room for information, while Level H provides greater recovery capability.

I also found that QR code security depends heavily on user awareness. A QR code may look completely normal even when it directs someone to a dangerous website. Users should inspect website addresses before entering personal information and avoid scanning codes from unknown sources.

5. Conclusion

This project helped me understand that QR codes are more than just images made of black and white squares. They use encoding methods and error-correction technology to store information and remain readable under certain conditions. However, their convenience also creates security risks. Understanding how QR codes work makes it easier to recognize both their technical advantages and potential dangers.

6. References

DENSO WAVE. (n.d.). Error correction feature. https://www.qrcode.com/en/about/error_correction.html

DENSO WAVE. (n.d.). Information capacity and versions of QR Code. https://www.qrcode.com/en/about/version.html

Federal Trade Commission. (2023). Scammers hide harmful links in QR codes to steal your information. https://consumer.ftc.gov/consumer-alerts/2023/12/scammers-hide-harmful-links-qr-codes-steal-your-information

Federal Bureau of Investigation. (2025, July 31). Unsolicited packages containing QR codes used to initiate fraud schemes. https://www.fbi.gov/investigate/cyber/alerts/2025/unsolicited-packages-containing-qr-codes-used-to-initiate-fraud-schemes
